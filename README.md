
local NPCSystem = {}

function NPCSystem:GetNPCs()
    local npcs = {}

    for _, object in ipairs(workspace:GetChildren()) do
        if object:IsA("Model") then
            local humanoid = object:FindFirstChildOfClass("Humanoid")

            if humanoid then
                table.insert(npcs, object)
            end
        end
    end

    return npcs
end

return NPCSystem

