ENT.Base = "base_nextbot" -- Mandatory for Nextbot logic
ENT.Spawnable = true

function ENT:Initialize()
    self:SetModel("models/infected/common_male_01.mdl") -- Use actual L4D2 models
    self.LoseTargetDist = 2000
    self.SearchRadius = 1000
end

function ENT:RunBehaviour()
    while (true) do
        local target = self:GetEnemy()
        if (IsValid(target)) then
            -- Movement logic: Chase the player
            self.loco:SetDesiredSpeed(250)
            self:MoveToPos(target:GetPos()) 
            self:PlaySequenceAndWait("run") -- Animation sequence name
        else
            -- Idle logic: Roam randomly
            self:MoveToPos(self:GetPos() + Vector(math.random(-512, 512), math.random(-512, 512), 0))
        end
        coroutine.yield()
    end
end

function ENT:GetEnemy()
    local ents = ents.FindInSphere(self:GetPos(), self.SearchRadius)
    for _, v in pairs(ents) do
        if (v:IsPlayer()) then return v end
    end
    return nil
end
