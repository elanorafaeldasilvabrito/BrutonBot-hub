local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Window = Rayfield:CreateWindow({
   Name = "FPS RED LOCK | SOLO & TEAM",
   LoadingTitle = "Localizando Alvos Vermelhos...",
   LoadingSubtitle = "by Gemini",
   ConfigurationPath = "RedLockConfig"
})

-- Variáveis de Configuração
local Plr = game.Players.LocalPlayer
local Camera = game.Workspace.CurrentCamera
local RunService = game:GetService("RunService")

local _G = {
    AutoLock = false,
    FOV = 150,
    EspActive = false,
    WalkSpeed = 16
}

-- Círculo de FOV Visual
local FOVCircle = Drawing.new("Circle")
FOVCircle.Thickness = 1
FOVCircle.Color = Color3.fromRGB(255, 0, 0) -- Cor do círculo: Vermelho
FOVCircle.Transparency = 0.8
FOVCircle.Visible = false

-- Função para achar qualquer Player (Alvo Vermelho)
local function GetClosestTarget()
    local target = nil
    local shortestDistance = _G.FOV

    for _, v in pairs(game.Players:GetPlayers()) do
        if v ~= Plr and v.Character and v.Character:FindFirstChild("Head") and v.Character:FindFirstChild("Humanoid") then
            if v.Character.Humanoid.Health <= 0 then continue end
            
            local pos, onScreen = Camera:WorldToViewportPoint(v.Character.Head.Position)
            if onScreen then
                local distance = (Vector2.new(Camera.ViewportSize.X/2, Camera.ViewportSize.Y/2) - Vector2.new(pos.X, pos.Y)).Magnitude
                if distance < shortestDistance then
                    target = v.Character.Head
                    shortestDistance = distance
                end
            end
        end
    end
    return target
end

-- --- ABA 1: COMBATE ---
local Tab1 = Window:CreateTab("Combate", 4483362458)

Tab1:CreateToggle({
   Name = "Auto-Lock (Prender na Cabeça)",
   CurrentValue = false,
   Callback = function(Value)
       _G.AutoLock = Value
       FOVCircle.Visible = Value
   end,
})

Tab1:CreateInput({
   Name = "Raio de Trava (FOV)",
   PlaceholderText = "150",
   Callback = function(Text)
       _G.FOV = tonumber(Text) or 150
   end,
})

-- --- ABA 2: VISUAL ---
local Tab2 = Window:CreateTab("Visual", 4483362171)

Tab2:CreateToggle({
   Name = "Marcar Inimigos de Vermelho (ESP)",
   CurrentValue = false,
   Callback = function(Value)
       _G.EspActive = Value
       -- Limpar se desligar
       if not Value then
           for _, p in pairs(game.Players:GetPlayers()) do
               if p.Character and p.Character:FindFirstChild("Highlight") then
                   p.Character.Highlight:Destroy()
               end
           end
       end
   end,
})

-- --- ABA 3: PLAYER ---
local Tab3 = Window:CreateTab("Player", 4483345956)

Tab3:CreateInput({
   Name = "Velocidade",
   PlaceholderText = "16",
   Callback = function(Text)
       _G.WalkSpeed = tonumber(Text) or 16
   end,
})

-- LOOP DE EXECUÇÃO
RunService.RenderStepped:Connect(function()
    -- Posiciona o FOV
    FOVCircle.Position = Vector2.new(Camera.ViewportSize.X / 2, Camera.ViewportSize.Y / 2)
    FOVCircle.Radius = _G.FOV

    -- Trava Automática
    if _G.AutoLock then
        local targetHead = GetClosestTarget()
        if targetHead then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, targetHead.Position)
        end
    end

    -- Atualiza Velocidade
    if Plr.Character and Plr.Character:FindFirstChild("Humanoid") then
        Plr.Character.Humanoid.WalkSpeed = _G.WalkSpeed
    end

    -- Força ESP Vermelho em todos os inimigos
    if _G.EspActive then
        for _, p in pairs(game.Players:GetPlayers()) do
            if p ~= Plr and p.Character then
                local h = p.Character:FindFirstChild("Highlight") or Instance.new("Highlight", p.Character)
                h.FillColor = Color3.fromRGB(255, 0, 0) -- Força a cor vermelha
                h.OutlineColor = Color3.fromRGB(255, 255, 255)
                h.Enabled = true
            end
        end
    end
end)
