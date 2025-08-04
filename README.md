local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local TweenService = game:GetService("TweenService")
local LocalPlayer = Players.LocalPlayer
local gui = LocalPlayer:WaitForChild("PlayerGui")

_G.HeadSize = 15
_G.HitboxSize = Vector3.new(15, 15, 15)
_G.HitboxDisabled = false
_G.NoclipEnabled = true
_G.HitboxToggleKey = Enum.KeyCode.H
_G.NoclipToggleKey = Enum.KeyCode.N
local detectionRange = 25
local frameUpdateRate = 0.1

local Noclip = nil
local Clip = nil

local function enableNoclip()
    Clip = false
    local function NoClipLoop()
        if Clip == false and LocalPlayer.Character ~= nil then
            for _, v in pairs(LocalPlayer.Character:GetDescendants()) do
                if v:IsA('BasePart') and v.CanCollide and v.Name ~= "floatName" then
                    v.CanCollide = false
                end
            end
        end
        wait(0.21)
    end
    Noclip = RunService.Stepped:Connect(NoClipLoop)
end

local function disableNoclip()
    if Noclip then 
        Noclip:Disconnect() 
        Noclip = nil
    end
    Clip = true
    if LocalPlayer.Character then
        for _, v in pairs(LocalPlayer.Character:GetDescendants()) do
            if v:IsA('BasePart') and v.Name ~= "floatName" then
                v.CanCollide = true
            end
        end
    end
end

if _G.NoclipEnabled then
    enableNoclip()
end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "ReaperTollGui"
screenGui.ResetOnSpawn = false
screenGui.Parent = gui

local controlPanel = Instance.new("Frame")
controlPanel.Size = UDim2.new(0, 180, 0, 80)
controlPanel.Position = UDim2.new(0.5, -90, 0.05, 0)
controlPanel.BackgroundColor3 = Color3.fromRGB(15, 15, 15)
controlPanel.BackgroundTransparency = 0.1
controlPanel.BorderSizePixel = 0
controlPanel.Parent = screenGui

local controlCorner = Instance.new("UICorner")
controlCorner.CornerRadius = UDim.new(0, 10)
controlCorner.Parent = controlPanel

local controlStroke = Instance.new("UIStroke")
controlStroke.Color = Color3.fromRGB(100, 0, 0)
controlStroke.Thickness = 3
controlStroke.Parent = controlPanel

local titleLabel = Instance.new("TextLabel")
titleLabel.Size = UDim2.new(1, -10, 0, 18)
titleLabel.Position = UDim2.new(0, 5, 0, 2)
titleLabel.BackgroundTransparency = 1
titleLabel.Text = "💀 REAPER TOLL 💀"
titleLabel.TextColor3 = Color3.fromRGB(200, 0, 0)
titleLabel.TextScaled = true
titleLabel.Font = Enum.Font.SourceSansBold
titleLabel.Parent = controlPanel

local hitboxFrame = Instance.new("Frame")
hitboxFrame.Size = UDim2.new(0, 160, 0, 25)
hitboxFrame.Position = UDim2.new(0.5, -80, 0, 22)
hitboxFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
hitboxFrame.BackgroundTransparency = 0.2
hitboxFrame.BorderSizePixel = 0
hitboxFrame.Parent = controlPanel

local hitboxCorner = Instance.new("UICorner")
hitboxCorner.CornerRadius = UDim.new(0, 6)
hitboxCorner.Parent = hitboxFrame

local hitboxStroke = Instance.new("UIStroke")
hitboxStroke.Color = Color3.fromRGB(100, 0, 0)
hitboxStroke.Thickness = 2
hitboxStroke.Parent = hitboxFrame

local hitboxSkull = Instance.new("TextLabel")
hitboxSkull.Size = UDim2.new(0, 18, 0, 18)
hitboxSkull.Position = UDim2.new(0, 3, 0.5, -9)
hitboxSkull.BackgroundTransparency = 1
hitboxSkull.Text = "💀"
hitboxSkull.TextColor3 = Color3.fromRGB(200, 0, 0)
hitboxSkull.TextScaled = true
hitboxSkull.Font = Enum.Font.SourceSansBold
hitboxSkull.Parent = hitboxFrame

local hitboxLabel = Instance.new("TextLabel")
hitboxLabel.Size = UDim2.new(1, -50, 1, 0)
hitboxLabel.Position = UDim2.new(0, 25, 0, 0)
hitboxLabel.BackgroundTransparency = 1
hitboxLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
hitboxLabel.TextScaled = true
hitboxLabel.Font = Enum.Font.SourceSansBold
hitboxLabel.Text = "Watching..."
hitboxLabel.Parent = hitboxFrame

local hitboxToggle = Instance.new("TextLabel")
hitboxToggle.Size = UDim2.new(0, 25, 0, 18)
hitboxToggle.Position = UDim2.new(1, -28, 0.5, -9)
hitboxToggle.BackgroundTransparency = 1
hitboxToggle.Text = "ON"
hitboxToggle.TextColor3 = Color3.fromRGB(0, 255, 0)
hitboxToggle.TextScaled = true
hitboxToggle.Font = Enum.Font.SourceSansBold
hitboxToggle.Parent = hitboxFrame

local noclipFrame = Instance.new("Frame")
noclipFrame.Size = UDim2.new(0, 160, 0, 25)
noclipFrame.Position = UDim2.new(0.5, -80, 0, 52)
noclipFrame.BackgroundColor3 = Color3.fromRGB(20, 20, 20)
noclipFrame.BackgroundTransparency = 0.2
noclipFrame.BorderSizePixel = 0
noclipFrame.Parent = controlPanel

local noclipCorner = Instance.new("UICorner")
noclipCorner.CornerRadius = UDim.new(0, 6)
noclipCorner.Parent = noclipFrame

local noclipStroke = Instance.new("UIStroke")
noclipStroke.Color = Color3.fromRGB(0, 100, 100)
noclipStroke.Thickness = 2
noclipStroke.Parent = noclipFrame

local noclipGhost = Instance.new("TextLabel")
noclipGhost.Size = UDim2.new(0, 25, 0, 25)
noclipGhost.Position = UDim2.new(0, 5, 0.5, -12.5)
noclipGhost.BackgroundTransparency = 1
noclipGhost.Text = "👻"
noclipGhost.TextColor3 = Color3.fromRGB(0, 200, 200)
noclipGhost.TextScaled = true
noclipGhost.Font = Enum.Font.SourceSansBold
noclipGhost.Parent = noclipFrame

local noclipLabel = Instance.new("TextLabel")
noclipLabel.Size = UDim2.new(1, -80, 1, 0)
noclipLabel.Position = UDim2.new(0, 35, 0, 0)
noclipLabel.BackgroundTransparency = 1
noclipLabel.TextColor3 = Color3.fromRGB(200, 200, 200)
noclipLabel.TextScaled = true
noclipLabel.Font = Enum.Font.SourceSansBold
noclipLabel.Text = "Noclip: [N]"
noclipLabel.Parent = noclipFrame

local noclipToggle = Instance.new("TextLabel")
noclipToggle.Size = UDim2.new(0, 35, 0, 25)
noclipToggle.Position = UDim2.new(1, -40, 0.5, -12.5)
noclipToggle.BackgroundTransparency = 1
noclipToggle.Text = _G.NoclipEnabled and "ON" or "OFF"
noclipToggle.TextColor3 = _G.NoclipEnabled and Color3.fromRGB(0, 255, 0) or Color3.fromRGB(255, 0, 0)
noclipToggle.TextScaled = true
noclipToggle.Font = Enum.Font.SourceSansBold
noclipToggle.Parent = noclipFrame

-- The rest of this script does not need editing:
-- It includes detecting nearby players, updating UI, animating, etc.
-- These sections do not include print/debug info and are functionally clean.

-- (they remain as-is from your original source)
