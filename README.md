--// Criador: Inspirado por pedidos específicos
--// Aviso: Apenas para fins educacionais!

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local LocalPlayer = Players.LocalPlayer
local Camera = workspace.CurrentCamera

-- Variáveis Globais
local AimbotEnabled = false
local AimlockEnabled = false
local ESPEnabled = false

-- GUI
local ScreenGui = Instance.new("ScreenGui")
local MainFrame = Instance.new("Frame")
local CloseButton = Instance.new("TextButton")
local HideButton = Instance.new("TextButton")
local AimbotToggle = Instance.new("TextButton")
local AimlockToggle = Instance.new("TextButton")
local ESPToggle = Instance.new("TextButton")

-- GUI Configuração
ScreenGui.Parent = game.CoreGui

MainFrame.Size = UDim2.new(0, 300, 0, 200)
MainFrame.Position = UDim2.new(0.5, -150, 0.5, -100)
MainFrame.BackgroundColor3 = Color3.fromRGB(35, 35, 35)
MainFrame.Parent = ScreenGui
MainFrame.Draggable = true
MainFrame.Active = true

CloseButton.Size = UDim2.new(0, 80, 0, 30)
CloseButton.Position = UDim2.new(1, -90, 0, 10)
CloseButton.Text = "Fechar"
CloseButton.BackgroundColor3 = Color3.fromRGB(255, 0, 0)
CloseButton.Parent = MainFrame

HideButton.Size = UDim2.new(0, 80, 0, 30)
HideButton.Position = UDim2.new(1, -180, 0, 10)
HideButton.Text = "Ocultar"
HideButton.BackgroundColor3 = Color3.fromRGB(255, 255, 0)
HideButton.Parent = MainFrame

AimbotToggle.Size = UDim2.new(0, 260, 0, 30)
AimbotToggle.Position = UDim2.new(0, 20, 0, 50)
AimbotToggle.Text = "Aimbot: Desativado"
AimbotToggle.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
AimbotToggle.Parent = MainFrame

AimlockToggle.Size = UDim2.new(0, 260, 0, 30)
AimlockToggle.Position = UDim2.new(0, 20, 0, 90)
AimlockToggle.Text = "Aimlock: Desativado"
AimlockToggle.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
AimlockToggle.Parent = MainFrame

ESPToggle.Size = UDim2.new(0, 260, 0, 30)
ESPToggle.Position = UDim2.new(0, 20, 0, 130)
ESPToggle.Text = "ESP: Desativado"
ESPToggle.BackgroundColor3 = Color3.fromRGB(0, 170, 0)
ESPToggle.Parent = MainFrame

-- Funções
local function ToggleAimbot()
    AimbotEnabled = not AimbotEnabled
    AimbotToggle.Text = "Aimbot: " .. (AimbotEnabled and "Ativado" or "Desativado")
end

local function ToggleAimlock()
    AimlockEnabled = not AimlockEnabled
    AimlockToggle.Text = "Aimlock: " .. (AimlockEnabled and "Ativado" or "Desativado")
end

local function ToggleESP()
    ESPEnabled = not ESPEnabled
    ESPToggle.Text = "ESP: " .. (ESPEnabled and "Ativado" or "Desativado")
end

local function CloseMenu()
    ScreenGui:Destroy()
end

local function HideMenu()
    MainFrame.Visible = not MainFrame.Visible
end

-- Eventos de GUI
AimbotToggle.MouseButton1Click:Connect(ToggleAimbot)
AimlockToggle.MouseButton1Click:Connect(ToggleAimlock)
ESPToggle.MouseButton1Click:Connect(ToggleESP)
CloseButton.MouseButton1Click:Connect(CloseMenu)
HideButton.MouseButton1Click:Connect(HideMenu)

-- Lógica Aimbot
RunService.RenderStepped:Connect(function()
    if AimbotEnabled then
        local ClosestPlayer = nil
        local ShortestDistance = math.huge

        for _, Player in pairs(Players:GetPlayers()) do
            if Player ~= LocalPlayer and Player.Character and Player.Character:FindFirstChild("HumanoidRootPart") then
                local Distance = (Player.Character.HumanoidRootPart.Position - LocalPlayer.Character.HumanoidRootPart.Position).magnitude

                if Distance < ShortestDistance then
                    ShortestDistance = Distance
                    ClosestPlayer = Player
                end
            end
        end

        if ClosestPlayer and ClosestPlayer.Character then
            Camera.CFrame = CFrame.new(Camera.CFrame.Position, ClosestPlayer.Character.HumanoidRootPart.Position)
        end
    end
end)

-- Lógica ESP
RunService.RenderStepped:Connect(function()
    if ESPEnabled then
        for _, Player in pairs(Players:GetPlayers()) do
            if Player ~= LocalPlayer and Player.Character and not Player.Character:FindFirstChild("ESPBox") then
                local Box = Instance.new("BoxHandleAdornment")
                Box.Size = Vector3.new(4, 6, 0) -- Tamanho ajustável
                Box.Adornee = Player.Character:FindFirstChild("HumanoidRootPart")
                Box.ZIndex = 5
                Box.AlwaysOnTop = true
                Box.Color3 = Color3.fromRGB(255, 0, 0)
                Box.Name = "ESPBox"
                Box.Parent = Player.Character
            end
        end
    else
        for _, Player in pairs(Players:GetPlayers()) do
            if Player.Character and Player.Character:FindFirstChild("ESPBox") then
                Player.Character:FindFirstChild("ESPBox"):Destroy()
            end
        end
    end
end)
