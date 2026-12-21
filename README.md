-- KIKO / VILLAINS   •   Menu local de treino para uma sessão privada autorizada
-- Luau do cliente Roblox com acesso normal a PlayerGui. Sem módulos externos.
-- 1. Na arena, toca em "Marcar vilão" e depois num inimigo. Volta a tocar
--    no botão para limpar a seleção. Por omissão procura tags ou pastas.
-- 2. Usa Arma com uma Tool equipada, ou Proximidade para ataque automático
--    do próprio jogo. O botão à direita altera a distância de paragem.
-- 3. Toca em Auto farm para iniciar ou parar. O título minimiza, × fecha.
-- A seleção manual só segue NPCs vivos com o mesmo nome no mesmo grupo.
-- Ações personalizadas e recompensas dependem do jogo. O cliente não
-- consegue confirmar que a sessão é privada. Usa apenas na sessão autorizada.

local Players = game:GetService("Players")
local Tags = game:GetService("CollectionService")
local Run = game:GetService("RunService")
local Input = game:GetService("UserInputService")
local me = Players.LocalPlayer
assert(me, "Este menu requer Luau no cliente Roblox.")
local gui = me:WaitForChild("PlayerGui", 15)
assert(gui, "PlayerGui indisponível.")
local uiName = "KikoVillainsLocal"
if gui:FindFirstChild(uiName) then return end
local screen = Instance.new("ScreenGui")
screen.Name = uiName
screen.ResetOnSpawn = false
screen.DisplayOrder = 20

local TAGS = {"Villain", "Enemy"}
local FOLDERS = {"Villains", "Enemies"}
local SEARCH, COOLDOWN = 140, 0.55
local distances = {5, 10, 18}
local distanceIndex = 1
local modes = {"Arma", "Proximidade"}
local modeIndex = 1
local chosenName, chosenGroup, picking = nil, nil, false

-- Interface utilizável com rato ou toque.
local rgb = Color3.fromRGB
local ink, dim, mint = rgb(240,245,251), rgb(175,190,214), rgb(98,239,188)
local base, card = rgb(16,21,32), rgb(37,47,67)
local function rounded(object, radius)
    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, radius)
    corner.Parent = object
end
local box = Instance.new("Frame")
box.Name = "ModMenu"
box.Position = UDim2.fromOffset(10, 12)
box.BackgroundColor3 = base
box.BorderSizePixel = 0
rounded(box, 14)
box.Parent = screen

local function item(class, name, x, y, w, h, text, size, color, background)
    local obj = Instance.new(class)
    obj.Name = name
    obj.Position = UDim2.fromOffset(x, y)
    obj.Size = UDim2.fromOffset(w, h)
    obj.BackgroundTransparency = background and 0 or 1
    obj.BackgroundColor3 = background or base
    obj.BorderSizePixel = 0
    obj.Font = Enum.Font.GothamMedium
    obj.TextSize = size
    obj.TextColor3 = color
    obj.Text = text
    obj.TextTruncate = Enum.TextTruncate.AtEnd
    if background then rounded(obj, 9) end
    obj.Parent = box
    return obj
end
local title = item("TextButton","Header",4,1,195,42,"",14,mint)
title.Font = Enum.Font.GothamBold
local close = item("TextButton","Close",201,1,44,42,"×",23,dim)
local toggle = item("TextButton","Toggle",12,46,226,45,"",16,ink,card)
toggle.Font = Enum.Font.GothamBold
local mode = item("TextButton","Mode",12,99,137,42,"",13,ink,card)
local distance = item("TextButton","Range",155,99,83,42,"",13,ink,card)
local mark = item("TextButton","Mark",12,149,226,41,"",13,mint,card)
local status = item("TextLabel","Status",12,194,226,28,"",12,dim)
local enabled, folded = false, false
local function draw()
    box.Size = UDim2.fromOffset(folded and 151 or 250, folded and 44 or 228)
    title.Size = UDim2.fromOffset(folded and 143 or 195, 42)
    title.Text = folded and (enabled and "FARM ON   +" or "FARM OFF   +") or "KIKO   /   VILLAINS     −"
    title.TextColor3 = enabled and mint or ink
    for _, control in ipairs({toggle, mode, distance, mark, status, close}) do
        control.Visible = not folded
    end
    toggle.BackgroundColor3 = enabled and mint or card
    toggle.TextColor3 = enabled and base or ink
    toggle.Text = enabled and "Auto farm   •   ON" or "Auto farm   •   OFF"
    mode.Text = modes[modeIndex] .. "   ›"
    distance.Text = tostring(distances[distanceIndex]) .. " studs"
    mark.Text = chosenName and ("Limpar  ·  " .. chosenName) or "Marcar vilão"
    if picking then
        mark.Text = "Cancelar seleção"
        status.Text = "Toca num vilão vivo na arena"
    elseif not enabled then
        status.Text = chosenName and "Alvo escolhido. Liga o auto farm." or "Usa só na sessão privada"
    end
end

local function living(model)
    if not model or not model:IsA("Model") then return end
    local h = model:FindFirstChildOfClass("Humanoid")
    local root = model:FindFirstChild("HumanoidRootPart") or model.PrimaryPart
    if h and h.Health > 0 and root and root:IsA("BasePart") then return h, root end
end

-- Nunca aceita jogadores nem modelos dentro das personagens deles.
local function isNPC(model)
    if not model:IsA("Model") or not model:IsDescendantOf(workspace) then return false end
    local node = model
    while node and node ~= workspace do
        if node:IsA("Model") and (node == me.Character or Players:GetPlayerFromCharacter(node)) then
            return false
        end
        node = node.Parent
    end
    return true
end

-- A escolha usa apenas o objeto visível sob o dedo ou o cursor.
local function selectNPC(point)
    local cam = workspace.CurrentCamera
    if not cam then return end
    local cast = cam:ViewportPointToRay(point.X, point.Y)
    local filter = RaycastParams.new()
    filter.FilterType = Enum.RaycastFilterType.Exclude
    filter.FilterDescendantsInstances = {me.Character}
    local hit = workspace:Raycast(cast.Origin, cast.Direction * 400, filter)
    local obj = hit and hit.Instance
    while obj and obj ~= workspace do
        if living(obj) and isNPC(obj) then
            chosenName, chosenGroup, picking = obj.Name, obj.Parent, false
            draw()
            return
        end
        obj = obj.Parent
    end
    status.Text = "Toca num NPC vivo com Humanoid"
end

local ray = RaycastParams.new()
ray.FilterType = Enum.RaycastFilterType.Exclude
ray.RespectCanCollide = true
local function nearest(origin, character)
    local best, range, blocked = nil, SEARCH, false
    local function consider(model)
        if not isNPC(model) then return end
        local _, root = living(model)
        if not root then return end
        local delta = root.Position - origin
        local d = delta.Magnitude
        if d >= range then return end
        ray.FilterDescendantsInstances = {character, model}
        if d > 0.01 and workspace:Raycast(origin, delta, ray) then
            blocked = true
        else
            best, range = model, d
        end
    end
    if chosenName then
        if chosenGroup and (chosenGroup == workspace or chosenGroup:IsDescendantOf(workspace)) then
            for _, npc in ipairs(chosenGroup:GetChildren()) do
                if npc.Name == chosenName then consider(npc) end
            end
        end
    else
        for _, tag in ipairs(TAGS) do
            for _, npc in ipairs(Tags:GetTagged(tag)) do consider(npc) end
        end
        for _, name in ipairs(FOLDERS) do
            local folder = workspace:FindFirstChild(name)
            if folder then
                for _, npc in ipairs(folder:GetChildren()) do consider(npc) end
            end
        end
    end
    return best, range, blocked
end

-- Ativa apenas a Tool já equipada, respeitando a sua disponibilidade.
local nextAttack = 0
local function attack(character)
    if modeIndex == 2 then return "Em alcance" end
    local tool = character:FindFirstChildOfClass("Tool")
    if not tool then return "Sem arma (Tool)" end
    if not tool.Enabled then return "Em recarga" end
    local now = os.clock()
    if now >= nextAttack then
        nextAttack = now + COOLDOWN
        tool:Activate()
        task.delay(0.1, function()
            if tool.Parent == character then tool:Deactivate() end
        end)
    end
    return "A usar arma"
end

local controlled, goal = nil, nil
local function stopWalking()
    if controlled and controlled.Parent then controlled:Move(Vector3.zero, false) end
    controlled, goal = nil, nil
end
local function tickFarm()
    stopWalking()
    local character = me.Character
    local hum, root = living(character)
    if not hum or hum.Sit then status.Text = "À espera da personagem" return end
    local target, d, blocked = nearest(root.Position, character)
    if not target then
        status.Text = blocked and "Sem linha de visão" or "Sem alvo. Toca em Marcar vilão."
        if chosenName and not blocked then
            status.Text = "A aguardar  ·  " .. chosenName
            if chosenGroup ~= workspace and not chosenGroup:IsDescendantOf(workspace) then
                status.Text = "Limpa a seleção e marca de novo"
            end
        end
        return
    end
    local _, enemy = living(target)
    if not enemy then return end
    local action
    if d > distances[distanceIndex] then
        controlled, goal = hum, enemy
        action = "A seguir"
    else
        action = attack(character)
    end
    status.Text = action .. "  ·  " .. target.Name
end

local binding = "KikoVillainsLocal_Follow"
local elapsed = 0
local function update(dt)
    elapsed = elapsed + dt
    if elapsed >= 0.18 then
        elapsed = 0
        tickFarm()
    end
    if not controlled then return end
    local root = controlled.RootPart
    if not root or not goal or not goal.Parent or controlled.Health <= 0 then
        stopWalking()
        return
    end
    local delta = goal.Position - root.Position
    local flat = Vector3.new(delta.X, 0, delta.Z)
    if delta.Magnitude <= distances[distanceIndex] or flat.Magnitude < 0.05 then
        stopWalking()
    else
        controlled:Move(flat.Unit, false)
    end
end
local function setEnabled(on)
    if on == enabled then return end
    enabled = on
    if enabled then
        elapsed = 1
        status.Text = "A procurar vilões"
        Run:BindToRenderStep(binding, Enum.RenderPriority.Input.Value + 1, update)
    else
        Run:UnbindFromRenderStep(binding)
        stopWalking()
    end
    draw()
end
toggle.Activated:Connect(function()
    if picking then picking = false end
    setEnabled(not enabled)
end)
mark.Activated:Connect(function()
    setEnabled(false)
    if chosenName or picking then
        chosenName, chosenGroup, picking = nil, nil, false
    else
        picking = true
    end
    draw()
end)
local inputConnection = Input.InputBegan:Connect(function(input, used)
    if used or not picking or folded then return end
    if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
        selectNPC(input.Position)
    end
end)
title.Activated:Connect(function()
    folded = not folded
    draw()
end)
mode.Activated:Connect(function()
    modeIndex = modeIndex % #modes + 1
    draw()
end)
distance.Activated:Connect(function()
    distanceIndex = distanceIndex % #distances + 1
    elapsed = 1
    draw()
end)
local closed = false
local function shutdown()
    if closed then return end
    closed = true
    inputConnection:Disconnect()
    setEnabled(false)
end
close.Activated:Connect(function()
    shutdown()
    screen:Destroy()
end)
screen.Destroying:Connect(shutdown)
draw()
screen.Parent = gui
