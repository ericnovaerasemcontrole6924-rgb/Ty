local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()

local function onTouch(hit)
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    local root = hit.Parent:FindFirstChild("HumanoidRootPart")

    if humanoid and root and hit.Parent ~= character then
        local myRoot = character:FindFirstChild("HumanoidRootPart")
        if myRoot then
            local force = Instance.new("BodyVelocity")
            force.Velocity = myRoot.CFrame.LookVector * 500
            force.MaxForce = Vector3.new(100000,100000,100000)
            force.Parent = root

            game.Debris:AddItem(force,0.2)
        end
    end
end

for _,part in pairs(character:GetChildren()) do
    if part:IsA("BasePart") then
        part.Touched:Connect(onTouch)
    end# Ty
