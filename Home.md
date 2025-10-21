Welcome to the - wiki!
cococ icsd
mcoweincpdoc

-- ضع هذا الكود في Script داخل الجزء (Part) الخاص بالآلة
local machine = script.Parent
local debounce = false

machine.Touched:Connect(function(hit)
    if debounce then return end
    debounce = true
    
    -- تشغيل الحركة
    local tweenService = game:GetService("TweenService")
    local goal = {Position = machine.Position + Vector3.new(0,5,0)}
    local tweenInfo = TweenInfo.new(1, Enum.EasingStyle.Linear)
    local tween = tweenService:Create(machine, tweenInfo, goal)
    tween:Play()
    
    tween.Completed:Wait()
    debounce = false
end)
-- ضع هذا الكود في Script داخل ServerScriptService
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- هنا تخزن الشخصية الجاهزة في ReplicatedStorage
local characterModel = ReplicatedStorage:WaitForChild("Cappuccino") -- اسم النموذج

Players.PlayerAdded:Connect(function(player)
    player.CharacterAdded:Connect(function(character)
        -- يضيف الشخصية الجاهزة للاعب عند دخوله
        local clone = characterModel:Clone()
        clone.Parent = workspace
        clone:SetPrimaryPartCFrame(CFrame.new(0,5,0)) -- مكان الظهور
    end)
end)