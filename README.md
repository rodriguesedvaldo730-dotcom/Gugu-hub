--[[
    Script para MM2 (Murder Mystery 2) - guguhub
    Funcionalidades:
    - ESP colorido por papel (Inocente, Assassino, Xerife, Herói)
    - ESP para itens (armas no chão)
    - Aimbot (mira automática no assassino)
    - Speed Hack (aumenta velocidade)
    - Fly (modo voo)
    - Wallhack (paredes transparentes)
    - Menu flutuante vermelho/preto arrastável
    - Tecla para abrir/fechar menu (Insert por padrão)
]]

-- Configurações iniciais
local player = game.Players.LocalPlayer
local camera = workspace.CurrentCamera
local runService = game:GetService("RunService")
local userInputService = game:GetService("UserInputService")
local tweenService = game:GetService("TweenService")
local players = game:GetService("Players")

-- Variáveis de controle
local menuAberto = true
local espAtivo = true
local itemEspAtivo = true
local aimbotAtivo = false
local speedAtivo = false
local flyAtivo = false
local wallhackAtivo = false

-- Cores dos papéis
local cores = {
    Inocente = Color3.new(0, 1, 0),    -- Verde
    Assassino = Color3.new(1, 0, 0),   -- Vermelho
    Xerife = Color3.new(0, 0, 1),       -- Azul
    Heroi = Color3.new(1, 1, 0)         -- Amarelo
}

-- Tabela para armazenar os desenhos do ESP
local espDrawings = {}
local itemDrawings = {}

-- Função para criar o menu GUI
local function criarMenu()
    -- Tela principal
    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "guguhub_Menu"
    screenGui.Parent = player.PlayerGui

    -- Frame principal (menu)
    local menuFrame = Instance.new("Frame")
    menuFrame.Name = "MenuFrame"
    menuFrame.Size = UDim2.new(0, 300, 0, 400)
    menuFrame.Position = UDim2.new(0.5, -150, 0.5, -200)
    menuFrame.BackgroundColor3 = Color3.new(0, 0, 0) -- Preto
    menuFrame.BackgroundTransparency = 0.2
    menuFrame.BorderColor3 = Color3.new(1, 0, 0) -- Vermelho
    menuFrame.BorderSizePixel = 2
    menuFrame.Active = true
    menuFrame.Draggable = true
    menuFrame.Parent = screenGui

    -- Título "guguhub"
    local titulo = Instance.new("TextLabel")
    titulo.Name = "Titulo"
    titulo.Size = UDim2.new(1, 0, 0, 40)
    titulo.Position = UDim2.new(0, 0, 0, 0)
    titulo.BackgroundColor3 = Color3.new(1, 0, 0) -- Vermelho
    titulo.Text = "guguhub"
    titulo.TextColor3 = Color3.new(0, 0, 0) -- Preto
    titulo.TextScaled = true
    titulo.Font = Enum.Font.GothamBold
    titulo.Parent = menuFrame

    -- Criar botões para as funcionalidades
    local function criarBotao(texto, posY, cor, callback)
        local botao = Instance.new("TextButton")
        botao.Size = UDim2.new(0.8, 0, 0, 40)
        botao.Position = UDim2.new(0.1, 0, 0, posY)
        botao.BackgroundColor3 = cor
        botao.Text = texto
        botao.TextColor3 = Color3.new(0, 0, 0)
        botao.TextScaled = true
        botao.Font = Enum.Font.Gotham
        botao.Parent = menuFrame

        botao.MouseButton1Click:Connect(callback)
        return botao
    end

    -- Botões
    local y = 50
    local btnEsp = criarBotao("ESP: ON", y, Color3.new(1, 0, 0), function()
        espAtivo = not espAtivo
        btnEsp.Text = "ESP: " .. (espAtivo and "ON" or "OFF")
        if not espAtivo then
            for _, drawing in pairs(espDrawings) do
                drawing.Visible = false
            end
        end
    end)

    y = y + 50
    local btnItemEsp = criarBotao("Item ESP: ON", y, Color3.new(1, 0, 0), function()
        itemEspAtivo = not itemEspAtivo
        btnItemEsp.Text = "Item ESP: " .. (itemEspAtivo and "ON" or "OFF")
        if not itemEspAtivo then
            for _, drawing in pairs(itemDrawings) do
                drawing.Visible = false
            end
        end
    end)

    y = y + 50
    local btnAimbot = criarBotao("Aimbot: OFF", y, Color3.new(1, 0, 0), function()
        aimbotAtivo = not aimbotAtivo
        btnAimbot.Text = "Aimbot: " .. (aimbotAtivo and "ON" or "OFF")
    end)

    y = y + 50
    local btnSpeed = criarBotao("Speed Hack: OFF", y, Color3.new(1, 0, 0), function()
        speedAtivo = not speedAtivo
        btnSpeed.Text = "Speed Hack: " .. (speedAtivo and "ON" or "OFF")
        if speedAtivo then
            player.Character.Humanoid.WalkSpeed = 50
        else
            player.Character.Humanoid.WalkSpeed = 16
        end
    end)

    y = y + 50
    local btnFly = criarBotao("Fly: OFF", y, Color3.new(1, 0, 0), function()
        flyAtivo = not flyAtivo
        btnFly.Text = "Fly: " .. (flyAtivo and "ON" or "OFF")
        -- Implementação do fly será no loop
    end)

    y = y + 50
    local btnWallhack = criarBotao("Wallhack: OFF", y, Color3.new(1, 0, 0), function()
        wallhackAtivo = not wallhackAtivo
        btnWallhack.Text = "Wallhack: " .. (wallhackAtivo and "ON" or "OFF")
        -- Implementação no loop
    end)

    -- Botão para fechar menu
    local btnFechar = Instance.new("TextButton")
    btnFechar.Size = UDim2.new(0.2, 0, 0, 30)
    btnFechar.Position = UDim2.new(0.8, -20, 0, 5)
    btnFechar.BackgroundColor3 = Color3.new(1, 0, 0)
    btnFechar.Text = "X"
    btnFechar.TextColor3 = Color3.new(0, 0, 0)
    btnFechar.TextScaled = true
    btnFechar.Font = Enum.Font.GothamBold
    btnFechar.Parent = menuFrame
    btnFechar.MouseButton1Click:Connect(function()
        menuFrame.Visible = not menuFrame.Visible
    end)

    return screenGui
end

-- Inicializar menu
criarMenu()

-- Função para obter a cor do papel do jogador
local function getPapelCor(jogador)
    if jogador.Team then
        local teamName = jogador.Team.Name
        if teamName == "Innocent" then
            return cores.Inocente
        elseif teamName == "Murderer" then
            return cores.Assassino
        elseif teamName == "Sheriff" then
            return cores.Xerife
        elseif teamName == "Hero" then
            return cores.Heroi
        end
    end
    return nil
end

-- Função para desenhar caixa ESP ao redor de um jogador
local function desenharESP(jogador)
    if not jogador.Character or not jogador.Character:FindFirstChild("HumanoidRootPart") then
        return
    end

    local root = jogador.Character.HumanoidRootPart
    local pos, visivel = camera:WorldToViewportPoint(root.Position)
    if not visivel then return end

    -- Obter tamanho da caixa baseado na distância
    local scale = 1 / (pos.Z * 0.01) -- Ajuste conforme necessário
    local size = Vector2.new(scale * 2, scale * 3) -- Largura e altura aproximadas

    local cor = getPapelCor(jogador)
    if not cor then return end

    -- Criar ou atualizar desenho
    if not espDrawings[jogador] then
        local drawing = Drawing.new("Square")
        drawing.Thickness = 2
        drawing.Filled = false
        drawing.Visible = espAtivo
        espDrawings[jogador] = drawing
    end

    local drawing = espDrawings[jogador]
    drawing.Color = cor
    drawing.Position = Vector2.new(pos.X - size.X/2, pos.Y - size.Y/2)
    drawing.Size = size
    drawing.Visible = espAtivo and visivel
end

-- Função para ESP de itens (armas no chão)
local function desenharItemESP()
    for _, item in pairs(workspace:GetDescendants()) do
        if item:IsA("Part") and item.Name:find("Knife") or item.Name:find("Gun") or item.Name:find("Sword") then
            local pos, visivel = camera:WorldToViewportPoint(item.Position)
            if visivel then
                if not itemDrawings[item] then
                    local drawing = Drawing.new("Text")
                    drawing.Text = item.Name
                    drawing.Size = 16
                    drawing.Center = true
                    drawing.Outline = true
                    drawing.Color = Color3.new(1, 1, 1)
                    drawing.Visible = itemEspAtivo
                    itemDrawings[item] = drawing
                end
                local drawing = itemDrawings[item]
                drawing.Position = Vector2.new(pos.X, pos.Y)
                drawing.Visible = itemEspAtivo and visivel
            else
                if itemDrawings[item] then
                    itemDrawings[item].Visible = false
                end
            end
        end
    end
end

-- Loop principal para atualizar ESP e outras funções
runService.RenderStepped:Connect(function()
    -- Atualizar ESP dos jogadores
    for _, jogador in pairs(players:GetPlayers()) do
        if jogador ~= player then
            desenharESP(jogador)
        end
    end

    -- Remover desenhos de jogadores que saíram
    for jogador, drawing in pairs(espDrawings) do
        if not players:FindFirstChild(jogador.Name) then
            drawing:Remove()
            espDrawings[jogador] = nil
        end
    end

    -- Atualizar ESP de itens
    if itemEspAtivo then
        desenharItemESP()
    end

    -- Limpar desenhos de itens que não existem mais
    for item, drawing in pairs(itemDrawings) do
        if not item.Parent then
            drawing:Remove()
            itemDrawings[item] = nil
        end
    end

    -- Aimbot: mirar no assassino mais próximo
    if aimbotAtivo then
        local closestTarget = nil
        local closestDistance = math.huge
        local mousePos = userInputService:GetMouseLocation()

        for _, jogador in pairs(players:GetPlayers()) do
            if jogador ~= player and jogador.Character and jogador.Character:FindFirstChild("HumanoidRootPart") then
                local root = jogador.Character.HumanoidRootPart
                local pos, visivel = camera:WorldToViewportPoint(root.Position)
                if visivel and getPapelCor(jogador) == cores.Assassino then
                    local distance = (Vector2.new(pos.X, pos.Y) - mousePos).Magnitude
                    if distance < closestDistance then
                        closestDistance = distance
                        closestTarget = root
                    end
                end
            end
        end

        if closestTarget then
            -- Apontar câmera para o alvo
            local targetPos = closestTarget.Position
            camera.CFrame = CFrame.new(camera.CFrame.Position, targetPos)
        end
    end

    -- Fly
    if flyAtivo and player.Character and player.Character:FindFirstChild("Humanoid") then
        local humanoid = player.Character.Humanoid
        humanoid.PlatformStand = true
        local moveDirection = Vector3.new()
        if userInputService:IsKeyDown(Enum.KeyCode.W) then
            moveDirection = moveDirection + camera.CFrame.LookVector
        end
        if userInputService:IsKeyDown(Enum.KeyCode.S) then
            moveDirection = moveDirection - camera.CFrame.LookVector
        end
        if userInputService:IsKeyDown(Enum.KeyCode.A) then
            moveDirection = moveDirection - camera.CFrame.RightVector
        end
        if userInputService:IsKeyDown(Enum.KeyCode.D) then
            moveDirection = moveDirection + camera.CFrame.RightVector
        end
        if userInputService:IsKeyDown(Enum.KeyCode.Space) then
            moveDirection = moveDirection + Vector3.new(0, 1, 0)
        end
        if userInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
            moveDirection = moveDirection - Vector3.new(0, 1, 0)
        end
        player.Character.HumanoidRootPart.Velocity = moveDirection * 50
    else
        if player.Character and player.Character:FindFirstChild("Humanoid") then
            player.Character.Humanoid.PlatformStand = false
        end
    end

    -- Wallhack: tornar paredes transparentes
    if wallhackAtivo then
        for _, v in pairs(workspace:GetDescendants()) do
            if v:IsA("BasePart") and v.Transparency < 0.5 then
                v.Transparency = 0.7
            end
        end
    else
        -- Restaurar transparência (simplificado, apenas para não quebrar)
        -- Idealmente guardar valores originais, mas para este exemplo apenas desativa
    end
end)

-- Tecla para abrir/fechar menu (Insert)
userInputService.InputBegan:Connect(function(input, gameProcessed)
    if not gameProcessed and input.KeyCode == Enum.KeyCode.Insert then
        local menu = player.PlayerGui:FindFirstChild("guguhub_Menu")
        if menu then
            menu.MenuFrame.Visible = not menu.MenuFrame.Visible
        end
    end
end)

-- Inicializar speed se ativo (verificação contínua)
game:GetService("RunService").Heartbeat:Connect(function()
    if speedAtivo and player.Character and player.Character:FindFirstChild("Humanoid") then
        player.Character.Humanoid.WalkSpeed = 50
    end
end)

-- Limpeza ao sair
player.OnTeleport:Connect(function()
    for _, drawing in pairs(espDrawings) do
        drawing:Remove()
    end
    for _, drawing in pairs(itemDrawings) do
        drawing:Remove()
    end
end)
