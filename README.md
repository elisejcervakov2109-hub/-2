<roblox xmlns:xmime="http://www.w3.org/2005/05/xmlmime" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:noNamespaceSchemaLocation="http://www.roblox.com/roblox.xsd" version="4">
	<External>null</External>
	<External>nil</External>
	<Item class="Folder" referent="RBX1B0383025A394E198CE48D2B8C47B24B">
		<Properties>
			<BinaryString name="AttributesSerialize"></BinaryString>
			<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
			<bool name="DefinesCapabilities">false</bool>
			<string name="Name">Moon Animator 2</string>
			<int64 name="SourceAssetId">-1</int64>
			<BinaryString name="Tags">G35ob3Rzd2FwIw==</BinaryString>
		</Properties>
		<Item class="Folder" referent="RBX59304884A335490495556650F8F5481A">
			<Properties>
				<BinaryString name="AttributesSerialize"></BinaryString>
				<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
				<bool name="DefinesCapabilities">false</bool>
				<string name="Name">Classes</string>
				<int64 name="SourceAssetId">-1</int64>
				<BinaryString name="Tags"></BinaryString>
			</Properties>
			<Item class="Folder" referent="RBXDAFEF63666154AEAB6075F98CC5A5664">
				<Properties>
					<BinaryString name="AttributesSerialize"></BinaryString>
					<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
					<bool name="DefinesCapabilities">false</bool>
					<string name="Name">TrackItem</string>
					<int64 name="SourceAssetId">-1</int64>
					<BinaryString name="Tags"></BinaryString>
				</Properties>
				<Item class="ModuleScript" referent="RBXB110419CD817425D9DD72BB19710756D">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">Keyframe</string>
						<string name="ScriptGuid">{42CA2931-622B-4C2E-B46D-694A1BC811D0}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("TrackItem", "Ease")
local Keyframe = super:new()

local all_kfs = {}
local is_ease_colored = false

_g.set_kf_color = function(value)
	is_ease_colored = value
	for _, kf in pairs(all_kfs) do
		if kf.ease_colored ~= value then
			kf:_UpdateAppearance(value)
		end
	end
end

function Keyframe:new(frm_pos, Values, Eases)
	local ctor = super:new(frm_pos and _g.new_ui.Keyframe_single:Clone() or nil, 0, frm_pos)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if frm_pos then
		assert(Values ~= nil, "Value is nil.")

		ctor.TargetValues = Values
		ctor.value_count = 0
		ctor.EaseMap = Eases
		ctor.group = nil
		ctor.is_linear = true
		ctor.is_constant = false
		ctor.ease_colored = false
		
		if ctor.EaseMap == nil then
			ctor.EaseMap = {}
		end

		local maxInd = 0
		for ind, _ in pairs(ctor.TargetValues) do
			if ind > maxInd then
				maxInd = ind
			end
			if ctor.EaseMap[ind] == nil then
				ctor.EaseMap[ind] = Ease.LINEAR()
			end
			ctor.value_count = ctor.value_count + 1
		end
		ctor.width = maxInd
		ctor.group = maxInd > 0
		
		if ctor.group then
			ctor.UI:Destroy()
			ctor.UI = _g.new_ui.Keyframe_group:Clone()
			
			ctor:AddPaintedItem(ctor.UI.BG_Left.BG, {BackgroundColor3 = "main"})
			ctor:AddPaintedItem(ctor.UI.BG_Left.Border, {BackgroundColor3 = "third"})
			ctor:AddPaintedItem(ctor.UI.BG_Left.Select.UIStroke, {Color = "highlight"})
			ctor:AddPaintedItem(ctor.UI.BG_Right.BG, {BackgroundColor3 = "main"})
			ctor:AddPaintedItem(ctor.UI.BG_Right.Border, {BackgroundColor3 = "third"})
			ctor:AddPaintedItem(ctor.UI.BG_Right.Select.UIStroke, {Color = "highlight"})
			ctor:AddPaintedItem(ctor.UI.BG_Middle.BG, {BackgroundColor3 = "main"})
			ctor:AddPaintedItem(ctor.UI.BG_Middle.Border, {BackgroundColor3 = "third"})
			ctor:AddPaintedItem(ctor.UI.BG_Middle.Select.UIStroke, {Color = "highlight"})	
			ctor:AddPaintedItem(ctor.UI.BG_Middle.Line, {BackgroundColor3 = "third"})
			ctor:AddPaintedItem(ctor.UI.Start, {BackgroundColor3 = "third"})
			ctor:AddPaintedItem(ctor.UI.End, {BackgroundColor3 = "third"})
		else
			ctor:AddPaintedItem(ctor.UI.Middle, {BackgroundColor3 = "third"})
			ctor:AddPaintedItem(ctor.UI.BG, {BackgroundColor3 = "main"})
			ctor:AddPaintedItem(ctor.UI.Border, {BackgroundColor3 = "third"})
			ctor:AddPaintedItem(ctor.UI.Select.UIStroke, {Color = "highlight"})
		end	
		
		Keyframe._UpdateAppearance(ctor, is_ease_colored)
		all_kfs[tostring(ctor)] = ctor
		
		_g.GuiLib:AddInput(ctor.UI, {drag = {
			caller_obj = ctor, render_loop = true,
			func_start = super._TrackItemDragBegin, func_changed = super._TrackItemDragChanged, func_ended = super._TrackItemDragEnd,
		}})
	end

	return ctor
end

function Keyframe.Detableize(kf_tbl)
	local new_EaseMap
	if kf_tbl.EaseMap then
		new_EaseMap = {}
		if kf_tbl.EaseMap._tblType then
			new_EaseMap[0] = Ease.Detableize(kf_tbl.EaseMap)
		else
			for ind, ease_tbl in pairs(kf_tbl.EaseMap) do
				new_EaseMap[ind] = Ease.Detableize(ease_tbl)
			end
		end
	end
	if type(kf_tbl.TargetValues) ~= "table" then
		kf_tbl.TargetValues = {[0] = kf_tbl.TargetValues}
	end
	return Keyframe:new(kf_tbl.frm_pos, kf_tbl.TargetValues, new_EaseMap)
end

function Keyframe.Deserialize(kf_folder)
	if tonumber(kf_folder.Name) == nil or kf_folder:FindFirstChild("Values") == nil 
	or kf_folder.Values:FindFirstChild("0") == nil then return false, 1 end

	local Values = {}
	local maxInd = 0
	if kf_folder.Values:FindFirstChild("EnumType") then
		for _, val in pairs(kf_folder.Values:GetChildren()) do
			local ind = tonumber(val.Name)
			if ind then
				Values[ind] = Enum[kf_folder.Values.EnumType.Value][val.Value]
				if ind > maxInd then
					maxInd = ind
				end
			end
		end
	elseif kf_folder.Values:FindFirstChild("Vector2") then
		for _, val in pairs(kf_folder.Values:GetChildren()) do
			local ind = tonumber(val.Name)
			if ind then
				Values[ind] = Vector2.new(val.Value.X, val.Value.Y)
				if ind > maxInd then
					maxInd = ind
				end
			end
		end
	elseif kf_folder.Values:FindFirstChild("ColorSequence") then
		for _, val in pairs(kf_folder.Values:GetChildren()) do
			local ind = tonumber(val.Name)
			if ind then
				Values[ind] = ColorSequence.new(val.Value)
				if ind > maxInd then
					maxInd = ind
				end
			end
		end
	elseif kf_folder.Values:FindFirstChild("NumberSequence") then
		for _, val in pairs(kf_folder.Values:GetChildren()) do
			local ind = tonumber(val.Name)
			if ind then
				Values[ind] = NumberSequence.new(val.Value)
				if ind > maxInd then
					maxInd = ind
				end
			end
		end
	elseif kf_folder.Values:FindFirstChild("NumberRange") then
		for _, val in pairs(kf_folder.Values:GetChildren()) do
			local ind = tonumber(val.Name)
			if ind then
				Values[ind] = NumberRange.new(val.Value, val.Value)
				if ind > maxInd then
					maxInd = ind
				end
			end
		end
	else
		for _, val in pairs(kf_folder.Values:GetChildren()) do
			local ind = tonumber(val.Name)
			if ind then
				if val.Value == nil then
					Values[ind] = _g.NIL_VALUE
				else
					Values[ind] = val.Value
				end
				if ind > maxInd then
					maxInd = ind
				end
			end
		end
	end

	local Eases = {}
	if kf_folder:FindFirstChild("Eases") then
		for _, ease_folder in pairs(kf_folder.Eases:GetChildren()) do
			Eases[tonumber(ease_folder.Name)] = Ease.Deserialize(ease_folder)
		end
	elseif kf_folder:FindFirstChild("Ease") then
		Eases[maxInd] = Ease:new(kf_folder.Ease.Style.Value, {Direction = kf_folder.Ease.Direction.Value})
	end

	return Keyframe:new(tonumber(kf_folder.Name), Values, Eases)
end

function Keyframe:Destroy()
	all_kfs[tostring(self)] = nil
	if self.ParentTrack then
		self.ParentTrack:RemoveKeyframe(self)
	end
	for _, ease in pairs(self.EaseMap) do
		ease:Destroy()
	end
	super.Destroy(self)
end

function Keyframe:Tableize()
	local ease_tbls = {}
	for ind, ease in pairs(self.EaseMap) do
		ease_tbls[ind] = ease:Tableize()
	end
	return {_tblType = "Keyframe", frm_pos = self.frm_pos, EaseMap = ease_tbls, TargetValues = self.TargetValues, width = self.width}
end

function Keyframe:Serialize()
	local kf_folder = Instance.new("Folder")
	kf_folder.Name = tostring(self.frm_pos)

	local valuesFolder = Instance.new("Folder", kf_folder)
	valuesFolder.Name = "Values"

	local valType = self.ParentTrack.PropertyData[2]
	local holder = _g.ItemTable.PropertyTypeHolders[valType]

	if valType == "EnumItem" then
		if self.ParentTrack then
			local enumType = Instance.new("StringValue", valuesFolder)
			enumType.Name = "EnumType"
			enumType.Value = self.ParentTrack.PropertyData.SpecialEnum and self.ParentTrack.PropertyData.SpecialEnum or self.ParentTrack.property
		end

		for pos, val in pairs(self.TargetValues) do
			local newVal = holder:Clone()
			newVal.Name = tostring(pos)
			newVal.Value = val.Name
			newVal.Parent = valuesFolder
		end
	elseif valType == "Vector2" then
		local ind = Instance.new("IntValue", valuesFolder)
		ind.Name = "Vector2"

		for pos, val in pairs(self.TargetValues) do
			local newVal = holder:Clone()
			newVal.Name = tostring(pos)
			newVal.Value = Vector3.new(val.X, val.Y, 0)
			newVal.Parent = valuesFolder
		end
	elseif valType == "ColorSequence" or valType == "NumberSequence" then
		local ind = Instance.new("IntValue", valuesFolder)
		ind.Name = valType
		
		for pos, val in pairs(self.TargetValues) do
			local newVal = holder:Clone()
			newVal.Name = tostring(pos)
			newVal.Value = val.Keypoints[1].Value
			newVal.Parent = valuesFolder
		end
	elseif valType == "NumberRange" then
		local ind = Instance.new("IntValue", valuesFolder)
		ind.Name = valType

		for pos, val in pairs(self.TargetValues) do
			local newVal = holder:Clone()
			newVal.Name = tostring(pos)
			newVal.Value = val.Min
			newVal.Parent = valuesFolder
		end
	else
		for pos, val in pairs(self.TargetValues) do
			local newVal = holder:Clone()
			newVal.Name = tostring(pos)
			if val ~= _g.NIL_VALUE then
				newVal.Value = val
			end
			newVal.Parent = valuesFolder
		end
	end

	local eases_folder
	for ind, ease in pairs(self.EaseMap) do
		if ease.ease_type ~= "Linear" then
			if eases_folder == nil then
				eases_folder = Instance.new("Folder", kf_folder)
				eases_folder.Name = "Eases"
			end
			local ease_folder = ease:Serialize()
			ease_folder.Name = tostring(ind)
			ease_folder.Parent = eases_folder
		end
	end

	return kf_folder
end

function Keyframe:_UpdateAppearance(ease_colored)
	if ease_colored == nil then ease_colored = self.ease_colored end
	
	local target_ease = self.EaseMap[self.width]
	local ease_data = Ease.EASE_DATA[target_ease.ease_type]
	
	self.is_linear = target_ease.ease_type == "Linear"
	self.is_constant = target_ease.ease_type == "Constant"
	local track_sel = self.ParentTrack and self.ParentTrack.selected or false
	
	if self.group then 
		if ease_colored ~= self.ease_colored then
			self.ease_colored = ease_colored
			if ease_colored then
				self:RemovePaintedItem(self.UI.BG_Left.BG)
				self:RemovePaintedItem(self.UI.BG_Right.BG)
				self:RemovePaintedItem(self.UI.BG_Middle.BG)
			else
				self:AddPaintedItem(self.UI.BG_Left.BG, {BackgroundColor3 = "main"})
				self:AddPaintedItem(self.UI.BG_Right.BG, {BackgroundColor3 = "main"})
				self:AddPaintedItem(self.UI.BG_Middle.BG, {BackgroundColor3 = "main"})
				
				local has_left = self.UI:FindFirstChild("DirLeft"); if has_left then self:RemovePaintedItem(has_left.BG.UIStroke) has_left:Destroy() end
				local has_right = self.UI:FindFirstChild("DirRight"); if has_right then self:RemovePaintedItem(has_right.BG.UIStroke) has_right:Destroy() end
			end
		end

		if ease_colored then
			local color = Ease.EASE_DATA[self.EaseMap[self.width].ease_type].Color
			self.UI.BG_Left.BG.BackgroundColor3 = color
			self.UI.BG_Right.BG.BackgroundColor3 = color
			self.UI.BG_Middle.BG.BackgroundColor3 = color
			
			self:SetItemPaint(self.UI.BG_Middle.Border, {BackgroundColor3 = "main"})
			self:SetItemPaint(self.UI.BG_Left.Border, {BackgroundColor3 = "main"})
			self:SetItemPaint(self.UI.BG_Right.Border, {BackgroundColor3 = "main"})
			if not track_sel then
				self:SetItemPaint(self.UI.BG_Middle.Line, {BackgroundColor3 = "main"})
				self:SetItemPaint(self.UI.Start, {BackgroundColor3 = "main"})
				self:SetItemPaint(self.UI.End, {BackgroundColor3 = "main"})
			end
			
			local need_left = false; local has_left = self.UI:FindFirstChild("DirLeft")
			local need_right = false; local has_right = self.UI:FindFirstChild("DirRight")

			if ease_data.Params and ease_data.Params.Direction then
				if target_ease.params.Direction == "In" then
					need_left = true
				elseif target_ease.params.Direction == "Out" then
					need_right = true
				else
					need_left = true
					need_right = true
				end
			end
			
			if not need_left and has_left then 
				self:RemovePaintedItem(self.UI.DirLeft.BG.UIStroke) 
				self.UI.DirLeft:Destroy() 
			elseif need_left and not has_left then
				local new_left = _g.new_ui.DirLeft:Clone(); new_left.Parent = self.UI
				self:AddPaintedItem(new_left.BG.UIStroke, {Color = "text"})
			end
			
			if not need_right and has_right then 
				self:RemovePaintedItem(self.UI.DirRight.BG.UIStroke) 
				self.UI.DirRight:Destroy()
			elseif need_right and not has_right then
				local new_right = _g.new_ui.DirRight:Clone(); new_right.Parent = self.UI
				self:AddPaintedItem(new_right.BG.UIStroke, {Color = "text"})
			end
		else
			local border_color = (self.is_constant or self.is_linear) and "main" or "third"
			local def_color = self.is_constant and "bg" or (self.is_linear and "third" or "main")
			
			self:SetItemPaint(self.UI.BG_Middle.Border, {BackgroundColor3 = border_color})
			self:SetItemPaint(self.UI.BG_Left.Border, {BackgroundColor3 = border_color})
			self:SetItemPaint(self.UI.BG_Right.Border, {BackgroundColor3 = border_color})
			
			if not track_sel then
				self:SetItemPaint(self.UI.BG_Middle.Line, {BackgroundColor3 = border_color})
				self:SetItemPaint(self.UI.Start, {BackgroundColor3 = border_color})
				self:SetItemPaint(self.UI.End, {BackgroundColor3 = border_color})
			end
			
			self:SetItemPaint(self.UI.BG_Left.BG, {BackgroundColor3 = def_color})
			self:SetItemPaint(self.UI.BG_Right.BG, {BackgroundColor3 = def_color})
			self:SetItemPaint(self.UI.BG_Middle.BG, {BackgroundColor3 = def_color})
		end
	else
		if ease_colored ~= self.ease_colored then
			self.ease_colored = ease_colored
			if ease_colored then
				self:RemovePaintedItem(self.UI.BG)
			else
				self:AddPaintedItem(self.UI.BG, {BackgroundColor3 = "main"})
				local has_left = self.UI:FindFirstChild("DirLeft"); if has_left then self:RemovePaintedItem(has_left.BG.UIStroke) has_left:Destroy() end
				local has_right = self.UI:FindFirstChild("DirRight"); if has_right then self:RemovePaintedItem(has_right.BG.UIStroke) has_right:Destroy() end
			end
		end

		if ease_colored then
			self.UI.BG.BackgroundColor3 = Ease.EASE_DATA[self.EaseMap[self.width].ease_type].Color
			if not track_sel then
				self:SetItemPaint(self.UI.Middle, {BackgroundColor3 = "main"})
			end
			self:SetItemPaint(self.UI.Border, {BackgroundColor3 = "main"})
			
			local need_left = false; local has_left = self.UI:FindFirstChild("DirLeft")
			local need_right = false; local has_right = self.UI:FindFirstChild("DirRight")

			if ease_data.Params and ease_data.Params.Direction then
				if target_ease.params.Direction == "In" then
					need_left = true
				elseif target_ease.params.Direction == "Out" then
					need_right = true
				else
					need_left = true
					need_right = true
				end
			end

			if not need_left and has_left then 
				self:RemovePaintedItem(self.UI.DirLeft.BG.UIStroke) 
				self.UI.DirLeft:Destroy() 
			elseif need_left and not has_left then
				local new_left = _g.new_ui.DirLeft:Clone(); new_left.Parent = self.UI
				self:AddPaintedItem(new_left.BG.UIStroke, {Color = "text"})
			end

			if not need_right and has_right then 
				self:RemovePaintedItem(self.UI.DirRight.BG.UIStroke) 
				self.UI.DirRight:Destroy()
			elseif need_right and not has_right then
				local new_right = _g.new_ui.DirRight:Clone(); new_right.Parent = self.UI
				self:AddPaintedItem(new_right.BG.UIStroke, {Color = "text"})
			end
		else
			local border_color = (self.is_constant or self.is_linear) and "main" or "third"
			local def_line_color = self.selected and "highlight" or border_color
			local def_color = self.is_constant and "bg" or (self.is_linear and "third" or "main")
			
			self:SetItemPaint(self.UI.Border, {BackgroundColor3 = border_color})
			if not track_sel then
				self:SetItemPaint(self.UI.Middle, {BackgroundColor3 = border_color})
			end
			self:SetItemPaint(self.UI.BG, {BackgroundColor3 = def_color})
		end
	end
end

function Keyframe:_SetSelect(value)
	super._SetSelect(self, value)
	
	local def_line_color = self.ease_colored and "main" or ((self.is_constant or self.is_linear) and "main" or "third")
	local col = value and "highlight" or def_line_color
	local thick = value and 3 or 0
	
	if self.group then 
		self.UI.BG_Left.Border.Visible = not value
		self.UI.BG_Left.Select.UIStroke.Thickness = thick
		self.UI.BG_Right.Border.Visible = not value
		self.UI.BG_Right.Select.UIStroke.Thickness = thick
		self.UI.BG_Middle.Border.Visible = not value
		self.UI.BG_Middle.Select.UIStroke.Thickness = thick
	else
		self.UI.Select.UIStroke.Thickness = thick
		self.UI.Border.Visible = not value
	end
end

function Keyframe:IterateTargetValues(func)
	local allPos = {}
	for pos, _ in pairs(self.TargetValues) do
		table.insert(allPos, pos)
	end
	table.sort(allPos, function(a, b) return a < b end)

	for _, pos in pairs(allPos) do
		func(pos, self.TargetValues[pos], self.EaseMap[pos], pos + self.frm_pos)
	end
end

function Keyframe:GetTargetValue()
	return self.TargetValues[self.width]
end

function Keyframe:SetTargetValue(TargetValue)
	self.TargetValues[self.width] = TargetValue
end

function Keyframe:GetEase()
	return self.EaseMap[self.width]
end

function Keyframe:SetEase(Ease)
	self.EaseMap[self.width]:Destroy()
	self.EaseMap[self.width] = Ease
	self:_UpdateAppearance()
end

return Keyframe
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
				<Item class="ModuleScript" referent="RBXC6F86CEB8229482AA38029F4F6F48AEE">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">TrackItem</string>
						<string name="ScriptGuid">{0F31C31D-7AD2-42FA-B4D2-3E876629E17E}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("Object")

local TrackItem = super:new()
function TrackItem:new(UI, width, frm_pos)
	local ctor = super:new(UI)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor.UI = UI
		ctor.ParentTrack = nil
		ctor.width = width
		ctor.frm_pos = frm_pos
		ctor.selected = false
		
		ctor.LayerSystem = nil
		ctor.SelectionHandler = nil
		ctor.SelectedTrackItems = nil
		
		local overlay = Instance.new("ImageLabel")
		overlay.BackgroundTransparency = 1
		overlay.Name = "Click"
		overlay.Parent = ctor.UI
		overlay.Size = UDim2.new(1, 0, 1, 0)
		overlay.ZIndex = ctor.UI.ZIndex + 1
		overlay.Image = ctor.UI.Image
		overlay.ImageColor3 = Color3.new(0, 0, 0)
		overlay.ImageTransparency = 1
	end

	return ctor
end

do
	local iniFrmPos = nil
	local oldPos = nil
	local range
	local has_width

	local needs_click = false

	function TrackItem:init_ti_drag()
		if not self.SelectedTrackItems:Contains(self) then
			self.SelectionHandler:_DeselectAllTrackItems()
			self.SelectionHandler:_SelectTrackItem(self)
		end
		
		local front = self.UI.Parent
		self.UI.Parent = nil; self.UI.Parent = front

		iniFrmPos = self.frm_pos
		oldPos = iniFrmPos

		range = {math.huge, -math.huge}
		self.SelectedTrackItems:Iterate(function(self)
			if self.frm_pos < range[1] then
				range[1] = self.frm_pos
			end
			if self.frm_pos + self.width > range[2] then
				range[2] = self.frm_pos + self.width
			end
		end)
		range[1] = -range[1]
		range[2] = self.LayerSystem.length - range[2]

		has_width = self.width > 0 and self.width or nil

		self.LayerSystem:SetupTickFrameCoords(self.frm_pos, 0)
		self.LayerSystem:MoveTickActive(true, iniFrmPos, has_width)
		self.LayerSystem:ConnectScrollBounds(true, "h")
	end

	function TrackItem:_TrackItemDragBegin(ui, no_click)
		self.LayerSystem.PlaybackHandler:Stop()
		if no_click ~= true then
			if _g.Input:ControlHeld() or self.SelectedTrackItems:Contains(self) then
				needs_click = true
			else
				self.SelectionHandler:_TrackItemClicked(self)
				needs_click = false
			end
		else
			needs_click = false
		end
	end

	function TrackItem:_TrackItemDragChanged(ui, changed)
		if iniFrmPos == nil then
			if math.abs(changed.X) >= 4 then
				self:init_ti_drag()
			end
		else
			local newPos = self.LayerSystem:GetFrameAtMousePosition(0)
			if newPos ~= oldPos then
				local delta = math.clamp(newPos - iniFrmPos, range[1], range[2])
				for _, TI in pairs(self.SelectedTrackItems.Objects) do
					TI:_Position(TI.frm_pos + delta)
				end
				self.LayerSystem:UpdateMoveTick(iniFrmPos + delta, has_width)
				oldPos = newPos
			end
		end
	end

	function TrackItem:_TrackItemDragEnd(ui)
		if iniFrmPos == nil then
			if needs_click then
				self.SelectionHandler:_TrackItemClicked(self)
			end
		else
			local delta = math.clamp(oldPos - iniFrmPos, range[1], range[2])

			if delta ~= 0 then
				self.SelectionHandler.MoveTrackItemCallback(self.SelectedTrackItems.Objects, delta)
			end

			self.LayerSystem:MoveTickActive(false)
			self.LayerSystem:ConnectScrollBounds(false)
			iniFrmPos = nil
		end
	end
end

function TrackItem:Destroy()
	if self.ParentTrack then
		self.ParentTrack:RemoveTrackItem(self)
	end
	super.Destroy(self)
end

function TrackItem:_SetSelect(value)
	self.selected = value
end

function TrackItem:_Position(frm_pos)
	if frm_pos == nil then frm_pos = self.frm_pos end
	local per = frm_pos / self.ParentTrack.LayerSystem.length
	self.UI.Position = self.UI.Position - UDim2.new(self.UI.Position.X.Scale - per, 0, 0, 0)
	if self.pose_ui then
		self.pose_ui.Position = self.pose_ui.Position - UDim2.new(self.pose_ui.Position.X.Scale - per, 0, 0, 0)
	end
end

function TrackItem:_Size(width)
	if width == nil then width = self.width end
	self.UI.Size = self.UI.Size - UDim2.new(self.UI.Size.X.Scale - width / self.ParentTrack.LayerSystem.length)
end

return TrackItem
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
				<Item class="ModuleScript" referent="RBX81288272E3BE42A7BDF7D4F589B890E1">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">Marker</string>
						<string name="ScriptGuid">{1D223EDA-5F04-4D27-BE08-6D84797272C8}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("TrackItem")
local Marker = super:new()

function Marker:new(frm_pos)
	local ctor = super:new(frm_pos and _g.new_ui.Marker_group:Clone() or nil, 0, frm_pos)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if frm_pos then
		ctor.name = ""
		ctor.codeBegin = ""
		ctor.codeEnd = ""
		ctor.KFMarkers = {}
		
		ctor:AddPaintedItem(ctor.UI.BG_Left.BG, {BackgroundColor3 = "main"})
		ctor:AddPaintedItem(ctor.UI.BG_Left.Border, {BackgroundColor3 = "third"})
		ctor:AddPaintedItem(ctor.UI.BG_Left.Select.UIStroke, {Color = "highlight"})
		ctor:AddPaintedItem(ctor.UI.BG_Right.BG, {BackgroundColor3 = "main"})
		ctor:AddPaintedItem(ctor.UI.BG_Right.Border, {BackgroundColor3 = "third"})
		ctor:AddPaintedItem(ctor.UI.BG_Right.Select.UIStroke, {Color = "highlight"})
		ctor:AddPaintedItem(ctor.UI.BG_Middle.BG, {BackgroundColor3 = "main"})
		ctor:AddPaintedItem(ctor.UI.BG_Middle.Border, {BackgroundColor3 = "third"})
		ctor:AddPaintedItem(ctor.UI.BG_Middle.Select.UIStroke, {Color = "highlight"})	
		ctor:AddPaintedItem(ctor.UI.BG_Middle.Line, {BackgroundColor3 = "third"})
		ctor:AddPaintedItem(ctor.UI.Start, {BackgroundColor3 = "third"})
		ctor:AddPaintedItem(ctor.UI.End, {BackgroundColor3 = "third"})
		
		_g.GuiLib:AddInput(ctor.UI, {drag = {
			caller_obj = ctor, render_loop = true,
			func_start = super._TrackItemDragBegin, func_changed = super._TrackItemDragChanged, func_ended = super._TrackItemDragEnd,
		}})
	end

	return ctor
end

function Marker.Detableize(markerTbl)
	local newMarker = Marker:new(markerTbl.frm_pos)
	for propName, val in pairs(markerTbl) do
		if propName == "color" then
			newMarker:SetColor(val)
		elseif propName == "KFMarkers" then
			newMarker.KFMarkers = _g.deepcopy(val)
		elseif string.sub(propName, 1, 1) ~= "_" then
			newMarker[propName] = val
		end
	end
	return newMarker
end

function Marker.Deserialize(markerFolder)
	if tonumber(markerFolder.Name) == nil or markerFolder:FindFirstChild("width") == nil then 
		return false, 1
	end

	local NewMarker = Marker:new(tonumber(markerFolder.Name))

	for _, prop in pairs(markerFolder:GetChildren()) do
		if prop.Name == "KFMarkers" then
			for ind = 1, #prop:GetChildren() do
				local kfm = prop:FindFirstChild(ind)
				if kfm then
					table.insert(NewMarker.KFMarkers, {kfm.Value, kfm.Val.Value})
				end
			end
		else
			NewMarker[prop.Name] = prop.Value
		end
	end

	return NewMarker
end

function Marker:Destroy()
	if self.ParentTrack then
		self.ParentTrack:RemoveMarker(self)
	end
	super.Destroy(self)
end

function Marker:_Size(width)
	if width == nil then width = self.width end
	super._Size(self, width)
	self.UI.End.Visible = width > 0
end

function Marker:_SetSelect(value)
	super._SetSelect(self, value)
	
	local thick = value and 3 or 0
	
	self.UI.BG_Left.Border.Visible = not value
	self.UI.BG_Left.Select.UIStroke.Thickness = thick
	self.UI.BG_Right.Border.Visible = not value
	self.UI.BG_Right.Select.UIStroke.Thickness = thick
	self.UI.BG_Middle.Border.Visible = not value
	self.UI.BG_Middle.Select.UIStroke.Thickness = thick
end

function Marker:Tableize()
	return {_tblType = "Marker", frm_pos = self.frm_pos, name = self.name, width = self.width, codeBegin = self.codeBegin, codeEnd = self.codeEnd, KFMarkers = _g.deepcopy(self.KFMarkers)}
end

function Marker:Serialize()
	local markerFolder = Instance.new("Folder")
	markerFolder.Name = tostring(self.frm_pos)

	local widthVal = Instance.new("IntValue", markerFolder); widthVal.Name = "width"
	widthVal.Value = self.width

	if self.name ~= "" then
		local nameVal = Instance.new("StringValue", markerFolder); nameVal.Name = "name"
		nameVal.Value = self.name
	end
	if self.codeBegin ~= "" then
		local codeBeginVal = Instance.new("StringValue", markerFolder); codeBeginVal.Name = "codeBegin"
		codeBeginVal.Value = self.codeBegin
	end
	if self.codeEnd ~= "" then
		local codeEndVal = Instance.new("StringValue", markerFolder); codeEndVal.Name = "codeEnd"
		codeEndVal.Value = self.codeEnd
	end
	if #self.KFMarkers > 0 then
		local kfMarkerFolder = Instance.new("Folder", markerFolder)
		kfMarkerFolder.Name = "KFMarkers"

		for ind, kfMarker in pairs(self.KFMarkers) do
			local keyVal = Instance.new("StringValue", kfMarkerFolder)
			keyVal.Name = tostring(ind)
			keyVal.Value = kfMarker[1]

			local valueVal = Instance.new("StringValue", keyVal)
			valueVal.Name = "Val"
			valueVal.Value = kfMarker[2]
		end
	end

	return markerFolder
end

return Marker
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
			</Item>
			<Item class="ModuleScript" referent="RBXD8CBF8E8E1934B22A333926F43238141">
				<Properties>
					<BinaryString name="AttributesSerialize"></BinaryString>
					<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
					<bool name="DefinesCapabilities">false</bool>
					<Content name="LinkedSource"><null></null></Content>
					<string name="Name">ObjectGroup</string>
					<string name="ScriptGuid">{1FEE29BF-1F18-4630-B304-74300F310E81}</string>
					<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("Object")
local ObjectGroup = super:new()

function ObjectGroup:new(name)
	local ctor = super:new(name)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if name then
		ctor.name = name
		ctor.Objects = {}
		ctor.GroupLookup = {}
		ctor.size = 0

		ctor.dict = {}
		ctor.inds = {}
	end

	return ctor
end

function ObjectGroup:Destroy()
	self:Clear()
	super.Destroy(self)
end

function ObjectGroup:Move(Object, index)
	assert(self.dict[tostring(Object)] ~= nil, "Object does not exist in ObjectGroup.")
	self:Remove(Object)
	self:Insert(Object, index)
end

function ObjectGroup:Add(Object)
	self:Insert(Object, self.size + 1)
end

function ObjectGroup:Insert(Object, index)
	assert(Object.ParentObjectGroups, "Object is not a Object.")
	assert(self.dict[tostring(Object)] == nil and index ~= nil, "Object already exists in ObjectGroup.")
	assert(index <= self.size + 1, "Index out of bounds.")

	for i = index, self.size, 1 do
		self.inds[tostring(self.Objects[i])] = i + 1
	end

	Object.ParentObjectGroups[tostring(self)] = self
	self.dict[tostring(Object)] = Object
	self.inds[tostring(Object)] = index
	table.insert(self.Objects, index, Object)
	if _g.objIsType(Object, "ObjectGroup") then
		self.GroupLookup[Object.name] = Object
	end

	self.size = self.size + 1
end

function ObjectGroup:Remove(Object)
	assert(self.dict[tostring(Object)] ~= nil, "Object does not exist in ObjectGroup.")
	
	local index = 1
	for ind, find in pairs(self.Objects) do
		if find == Object then
			index = ind
			Object.ParentObjectGroups[tostring(self)] = nil
			self.dict[tostring(Object)] = nil
			self.inds[tostring(Object)] = nil
			if _g.objIsType(Object, "ObjectGroup") then
				self.GroupLookup[Object.name] = nil
			end
			self.size = self.size - 1
			break
		end
	end
	table.remove(self.Objects, index)

	for i = index, self.size, 1 do
		local Target = self.Objects[i]
		self.inds[tostring(Target)] = i
	end

	return Object
end

function ObjectGroup:RemoveAt(index)
	assert(index <= self.size, "Index out of bounds.")
	return self:Remove(self.Objects[index])
end

function ObjectGroup:Clear()
	self:Iterate(function(Object, ContainingGroup)
		ContainingGroup:Remove(Object)
	end)
end

function ObjectGroup:IndexOf(Object)
	return self.inds[tostring(Object)]
end

function ObjectGroup:Iterate(func, object_filter)
	local copy = {}
	for _, Object in pairs(self.Objects) do
		table.insert(copy, Object)
	end

	for _, Object in pairs(copy) do
		if _g.objIsType(Object, "ObjectGroup") then
			Object:Iterate(func, object_filter)
		elseif object_filter == nil or _g.objIsType(Object, object_filter) then
			local res = func(Object, self)
			if res == false then
				break
			end
		end
	end
end

function ObjectGroup:Contains(Object)
	return self.dict[tostring(Object)] ~= nil
end

return ObjectGroup
]]></ProtectedString>
					<int64 name="SourceAssetId">-1</int64>
					<BinaryString name="Tags"></BinaryString>
				</Properties>
			</Item>
			<Item class="Folder" referent="RBXF3D085A2E04F4F06A87666D398C4A8D3">
				<Properties>
					<BinaryString name="AttributesSerialize"></BinaryString>
					<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
					<bool name="DefinesCapabilities">false</bool>
					<string name="Name">Window</string>
					<int64 name="SourceAssetId">-1</int64>
					<BinaryString name="Tags"></BinaryString>
				</Properties>
				<Item class="ModuleScript" referent="RBXAC4B250B26DF4318B7616DF6BFDC1272">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">Window</string>
						<string name="ScriptGuid">{5C723AC4-9A70-4900-B881-CDCE272D81C3}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("Object")
local Window = super:new()

_g.CurrentWindowFocused = nil

function Window:new(name, WindowData)
	local ctor = super:new(name)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if name then
		getfenv(0).Win = ctor
		
		ctor.name = name
		ctor.WindowData = WindowData
		ctor.UI = nil
		ctor.Contents = nil
		ctor.TitleBarSize = 31
		ctor.g_e = {}
		ctor.MenuBar = nil
		ctor._position_set = false

		ctor.ChildModal = nil
		ctor.ModalParent = nil

		ctor.PaletteWindows = {}
		ctor.PaletteParent = nil

		ctor.Visible = false
		ctor.Focused = false

		ctor.OnClose = nil
		ctor.OnOpen = nil
		ctor.OnModalOpen = nil
		ctor.OnFocusLost = nil
		ctor.OnFocusGained = nil
		ctor.OnMouseDown = nil
			ctor.MouseDownCon = nil
		ctor.SelChangedCon = nil
		ctor.DeactiveCon = nil
		
		ctor.MouseEnabled = false
		ctor.NeedsMouse = WindowData.NeedsMouse

		ctor.ScreenGui = _g.new_ui.Window.Window:Clone()
		ctor.ScreenGui.Name = name
		ctor.UI = ctor.ScreenGui.Frame

		ctor:AddPaintedItem(ctor.UI.BG, {BackgroundColor3 = "bg"})
		ctor:AddPaintedItem(ctor.UI.Border, {BackgroundColor3 = "main"})

		if WindowData.PaletteWindows then
			ctor.PaletteWindows = WindowData.PaletteWindows
		end
		
		if WindowData.IsPalette then
			 ctor.TitleBarSize = 24
		end
		ctor.UI.TitleBar.Size = UDim2.new(1, -2, 0, ctor.TitleBarSize)
		ctor.UI.TitleBar.Title.Text = WindowData.title
		ctor.UI.Size = WindowData.Contents.Size + UDim2.new(0, 2, 0, 2)

		_g.GuiLib:AddInput(ctor.UI.TitleBar, {drag = {
			caller_obj = ctor, func_start = Window.WindowDragBegin, func_changed = Window.WindowDragChanged, func_ended = Window.WindowDragEnded,
		}})
		ctor:AddPaintedItem(ctor.UI.TitleBar, {BackgroundColor3 = "second"})
		ctor:AddPaintedItem(ctor.UI.TitleBar.Frame, {BackgroundColor3 = "second"})
		ctor:AddPaintedItem(ctor.UI.TitleBar.Title, {TextColor3 = "text"})
		
		ctor:AddPaintedItem(ctor.UI.Border.TopHover, {BackgroundColor3 = "highlight"})
		ctor:AddPaintedItem(ctor.UI.Border.BottomHover, {BackgroundColor3 = "highlight"})
		ctor:AddPaintedItem(ctor.UI.Border.LeftHover, {BackgroundColor3 = "highlight"})
		ctor:AddPaintedItem(ctor.UI.Border.RightHover, {BackgroundColor3 = "highlight"})

		if WindowData.img then
			local moon_img = _g.new_ui.Window.MoonImg:Clone(); ctor.moon_img = moon_img
			moon_img.Parent = ctor.UI.TitleBar
			
			ctor:AddPaintedItem(moon_img, {BackgroundColor3 = "bg"})
			ctor:AddPaintedItem(moon_img.Border.UIStroke, {Color = "main"})
			ctor:AddPaintedItem(moon_img.Circle1, {BackgroundColor3 = "main"})
			ctor:AddPaintedItem(moon_img.Circle2, {BackgroundColor3 = "bg"})
			
			ctor:AddPaintedItem(moon_img.Circle3, {BackgroundColor3 = "bg"})
			ctor:AddPaintedItem(moon_img.Circle4, {BackgroundColor3 = "bg"})
			ctor:AddPaintedItem(moon_img.Circle5, {BackgroundColor3 = "bg"})
			ctor:AddPaintedItem(moon_img.Circle6, {BackgroundColor3 = "bg"})
			ctor:AddPaintedItem(moon_img.Circle7, {BackgroundColor3 = "bg"})
			
			ctor.UI.TitleBar.Title.Size 	= UDim2.new(1, -60, 1, 0)
			ctor.UI.TitleBar.Title.Position = UDim2.new(0, 30, 0, -1)
		else
			ctor.UI.TitleBar.Title.Size 	 = UDim2.new(1, -22, 1, 0)
			ctor.UI.TitleBar.Title.Position = UDim2.new(0, 11, 0, -1)
		end

		for button, _ in pairs(WindowData.Buttons) do
			local getBut = _g.new_ui.Window.Buttons[button]:Clone()
			getBut.Parent = ctor.UI.TitleBar.TitleButtons
			if button == "Close" then
				_g.GuiLib:AddInput(getBut, {click = {func = function() Window.Close(ctor, false) end}})
				ctor:AddPaintedItem(getBut.Cross, {TextColor3 = "text"})
				_g.GuiLib:AddInput(getBut, {hover = {caller_obj = ctor,
					func_start = function()
						self:SetItemPaint(getBut.Cross, {TextColor3 = "highlight"}, 2 * _g.Themer.QUICK_TWEEN)
					end,
					func_ended = function()
						self:SetItemPaint(getBut.Cross, {TextColor3 = "text"}, 2 * _g.Themer.QUICK_TWEEN)
					end,
				}})
			end
		end
		
		ctor.Contents = ctor.UI.Contents
		for _, ui in pairs(WindowData.Contents:GetChildren()) do
			ui.Parent = ctor.Contents
		end
		WindowData.Contents:Destroy()
		getfenv(0).UI = ctor.Contents 

		for _, obj in pairs(ctor.Contents:GetDescendants()) do
			if obj.ClassName == "StringValue" and obj.Name == "Element" then
				ctor.g_e[obj.Parent.Name] = obj.Parent
				if obj.Value == "Section" then
					ctor:AddPaintedItem(obj.Parent, {BackgroundColor3 = "bg"})
					ctor:AddPaintedItem(obj.Parent.UIStroke, {Color = "third"})
				elseif obj.Value == "LabelFrame" then
					ctor:AddPaintedItem(obj.Parent.Background, {BackgroundColor3 = "bg"})
					ctor:AddPaintedItem(obj.Parent.Background.UIStroke, {Color = "third"})
					ctor:AddPaintedItem(obj.Parent.LabelFrame, {BackgroundColor3 = "bg"})
					ctor:AddPaintedItem(obj.Parent.LabelFrame.Label, {TextColor3 = "main"})
				elseif obj.Value == "Tip" then
					ctor:AddPaintedItem(obj.Parent, {TextColor3 = "main"})
				else
					getfenv(0)[obj.Value] = require(_g.class[obj.Value])
				end
			end
		end

		if WindowData.MenuBar then
			WindowData.MenuBar.Window = ctor
			ctor.MenuBar = WindowData.MenuBar
			ctor.MenuBar.UI.Parent = ctor.UI
			
			local menu_y = ctor.MenuBar.UI.Size.Y.Offset

			ctor.Contents.Position = ctor.Contents.Position + UDim2.new(0, 0, 0, menu_y + ctor.TitleBarSize)
			ctor.Contents.Size = ctor.Contents.Size + UDim2.new(0, 0, 0, -(menu_y + ctor.TitleBarSize))

			ctor.UI.Size = ctor.UI.Size + UDim2.new(0, 0, 0, menu_y + ctor.TitleBarSize)
		else
			ctor.UI.Size = ctor.UI.Size + UDim2.new(0, 0, 0, ctor.TitleBarSize)
			ctor.Contents.Position = ctor.Contents.Position + UDim2.new(0, 0, 0, ctor.TitleBarSize)
			ctor.Contents.Size = ctor.Contents.Size + UDim2.new(0, 0, 0, -(ctor.TitleBarSize))
		end

		for _, sizer in pairs(ctor.UI.Resizers:GetChildren()) do
			sizer.Visible = (WindowData.resize == true or WindowData.ResizeIncrement ~= nil)
			_g.GuiLib:AddInput(sizer, {
				drag = {
					caller_obj = ctor, func_start = Window.ResizeBegan, func_changed = Window.ResizeChanged, func_ended = Window.ResizeEnded,
				},
				down = {
					mouse_but = Enum.UserInputType.MouseButton3, func = function() ctor:SetSize(ctor.DefaultSize[1], ctor.DefaultSize[2]) end,
				},
				hover = {
					caller_obj = ctor, func_start = Window.ResizeHoverBegan, func_ended = Window.ResizeHoverEnded,
				},
			})
		end

		local focusFunc = function()
			Window.GetFocus(ctor)
		end
		_g.GuiLib:AddInput(ctor.UI.InputBlocker, {down = {func = focusFunc}})
		_g.GuiLib:AddInput(ctor.UI.TitleBar, {down = {func = focusFunc}})
		
		if ctor.Contents:FindFirstChild("MinSize") == nil then
			ctor.MinSize = {ctor.UI.Size.X.Offset, ctor.UI.Size.Y.Offset}
		else
			ctor.MinSize = {ctor.Contents.MinSize.Value.X, ctor.Contents.MinSize.Value.Y}
			ctor.Contents.MinSize:Destroy()
		end
		ctor.DefaultSize = {ctor.UI.Size.X.Offset, ctor.UI.Size.Y.Offset}

		_g.Input:BindAction(ctor, ctor.name.."_Close", function()
			Window.Close(ctor)
		end, {"Escape"}, false)
		
		if ctor.g_e.Confirm then
			_g.Input:BindAction(ctor, ctor.name.."_CloseEnter", function()
				Window.Close(ctor, true)
			end, {"Return"}, false)
		end
		
		ctor:_MorphWindowBasedOnFocus(false)
	end

	return ctor
end

function Window:Destroy()
	for _, PWin in pairs(self.PaletteWindows) do
		_g.Windows[PWin]:Destroy()
	end
	_g.Windows[self.name] = nil
	self.ScreenGui:Destroy()
	super.Destroy(self)
end

function Window:SetTitle(title)
	self.UI.TitleBar.Title.Text = title
end

do
	function Window:GetSavedValue(key, default)
		local value = _g.plugin:GetSetting("MoonAnimator2_"..self.name.."_"..key)
		if value == nil or value == "" then
			_g.plugin:SetSetting("MoonAnimator2_"..self.name.."_"..key, default)
			value = default
		end
		return value
	end

	function Window:SaveValue(key, value)
		_g.plugin:SetSetting("MoonAnimator2_"..self.name.."_"..key, value)
		return true
	end
end

do
	local tweenTime = _g.Themer.QUICK_TWEEN

	function Window:_MorphWindowBasedOnFocus(focus)
		if focus then
			if self.ModalParent then
				local cur = self
				repeat
					cur = cur.ModalParent
				until cur.ModalParent == nil
				repeat
					cur.ScreenGui.Parent = nil
					cur.ScreenGui.Parent = _g.window_folder
					if #cur.PaletteWindows > 0 then
						for _, PWin in pairs(cur.PaletteWindows) do
							_g.Windows[PWin].ScreenGui.Parent = nil
							_g.Windows[PWin].ScreenGui.Parent = _g.window_folder
						end
					end
					cur = cur.ChildModal
				until cur.ChildModal == nil
			end

			self.ScreenGui.Parent = nil
			self.ScreenGui.Parent = _g.window_folder

			if #self.PaletteWindows > 0 then
				for _, PWin in pairs(self.PaletteWindows) do
					_g.Windows[PWin]:_MorphWindowBasedOnFocus(focus)
				end
			end

			self:SetItemPaint(self.UI.TitleBar, {BackgroundColor3 = "second"}, tweenTime)
			self:SetItemPaint(self.UI.TitleBar.Frame, {BackgroundColor3 = "second"}, tweenTime)
			self:SetItemPaint(self.UI.Border, {BackgroundColor3 = "main"}, tweenTime)
			
			self.Focused = true

			if self.MenuBar then
				self.MenuBar:SetEnabled(true)
			end
			if self.moon_img then
				self:SetItemPaint(self.moon_img.Border.UIStroke, {Color = "main"}, 6 * tweenTime)
				self:SetItemPaint(self.moon_img.Circle1, {BackgroundColor3 = "main"}, 6 * tweenTime)
				_g.Themer:QuickTween(self.moon_img.Circle2, 6 * tweenTime, {Position = UDim2.new(0, 5, 0, -1)})
				_g.Themer:QuickTween(self.moon_img.Circle3, 3 * tweenTime, {BackgroundTransparency = 1})
				_g.Themer:QuickTween(self.moon_img.Circle4, 3 * tweenTime, {BackgroundTransparency = 1})
				_g.Themer:QuickTween(self.moon_img.Circle5, 3 * tweenTime, {BackgroundTransparency = 1})
				_g.Themer:QuickTween(self.moon_img.Circle6, 3 * tweenTime, {BackgroundTransparency = 1})
				_g.Themer:QuickTween(self.moon_img.Circle7, 3 * tweenTime, {BackgroundTransparency = 1})
			end
			self.UI.InputBlocker.Visible = false
			self.UI.Resizers.Visible = true
		else
			if #self.PaletteWindows > 0 then
				for _, PWin in pairs(self.PaletteWindows) do
					_g.Windows[PWin]:_MorphWindowBasedOnFocus(focus)
				end
			end

			self:SetItemPaint(self.UI.TitleBar, {BackgroundColor3 = "third"}, tweenTime)
			self:SetItemPaint(self.UI.TitleBar.Frame, {BackgroundColor3 = "third"}, tweenTime)
			self:SetItemPaint(self.UI.Border, {BackgroundColor3 = "second"}, tweenTime)

			if self.MenuBar then
				self.MenuBar:SetEnabled(false)
			end
			if self.moon_img then
				self:SetItemPaint(self.moon_img.Border.UIStroke, {Color = "highlight"}, 6 * tweenTime)
				self:SetItemPaint(self.moon_img.Circle1, {BackgroundColor3 = "highlight"}, 6 * tweenTime)
				_g.Themer:QuickTween(self.moon_img.Circle2, 6 * tweenTime, {Position = UDim2.new(0, 14, 0, -10)})
				_g.Themer:QuickTween(self.moon_img.Circle3, (math.random(80, 180) / 10) * tweenTime, {BackgroundTransparency = 0.9})
				_g.Themer:QuickTween(self.moon_img.Circle4, (math.random(80, 180) / 10) * tweenTime, {BackgroundTransparency = 0.9})
				_g.Themer:QuickTween(self.moon_img.Circle5, (math.random(80, 180) / 10) * tweenTime, {BackgroundTransparency = 0.9})
				_g.Themer:QuickTween(self.moon_img.Circle6, (math.random(80, 180) / 10) * tweenTime, {BackgroundTransparency = 0.9})
				_g.Themer:QuickTween(self.moon_img.Circle7, (math.random(80, 180) / 10) * tweenTime, {BackgroundTransparency = 0.9})
			end
			self.UI.InputBlocker.Visible = true
			self.UI.Resizers.Visible = false
		end
	end

	function Window:Open(args)
		if not self.Visible and self.OnOpen then
			local ret = self.OnOpen(args)
			if not ret then return false end
		end

		if not self.ModalParent and not self._position_set then
			self.UI.Position = UDim2.new(0, math.floor(workspace.CurrentCamera.ViewportSize.X / 2 - self.UI.Size.X.Offset / 2), 
										  0, math.floor(workspace.CurrentCamera.ViewportSize.Y / 2  - self.UI.Size.Y.Offset / 2))
			self._position_set = true
		end

		self.ScreenGui.Parent = _g.window_folder

		self.Visible = true

		self.UI.Position = UDim2.new(0, math.clamp(self.UI.Position.X.Offset, 1, workspace.CurrentCamera.ViewportSize.X - self.UI.Size.X.Offset - 1), 
									 0, math.clamp(self.UI.Position.Y.Offset, 1, workspace.CurrentCamera.ViewportSize.Y - self.UI.Size.Y.Offset - 1))

		if not self.PaletteParent then
			self:GetFocus(true)
		end
		
		if self.FocusedTextBox then
			task.delay(0, function()
				self.FocusedTextBox:CaptureFocus()
				self.FocusedTextBox.SelectionStart = 1
			end)
		end

		return true
	end

	function Window:OpenModal(Modal, args)
		assert(self.ChildModal == nil, "Window already has a Modal.")
		assert(Modal.ModalParent == nil, "Modal is already open in a Window.")
		
		self:SetHidden(false)
		
		if args and args.pos then
			Modal.UI.Position = UDim2.new(0, args.pos.X.Offset, 0, args.pos.Y.Offset)
		else
			Modal.UI.Position = UDim2.new(0, _g.Mouse.X - 10, 0, _g.Mouse.Y + 10)
		end

		self.ChildModal = Modal
		Modal.ModalParent = self
		local ret = Modal:Open(args)
		if not ret then
			self.ChildModal = nil
			Modal.ModalParent = nil
			return false
		end
		if self.OnModalOpen then
			self.OnModalOpen()
		end
		return true
	end

	function Window:Close(args)
		if not self.UI.Visible then self:SetHidden(false) return false end
		if self.ChildModal then return false end

		if self.Visible and self.OnClose then
			local ret = self.OnClose(args)
			if not ret then return false end
		end

		self:ReleaseFocus(self.ModalParent)

		self.Visible = false
		self.ScreenGui.Parent = nil

		if self.ModalParent then
			self.ModalParent.ChildModal = nil
			self.ModalParent:GetFocus()
			self.ModalParent = nil
		else
			if _g.Windows.MoonAnimator.Visible then
				_g.Windows.MoonAnimator:GetFocus()
			end
		end

		return true
	end

	function Window:Toggle(args)
		if not self.Visible then
			return self:Open(args)
		else
			return self:Close(false)
		end
	end
	
	function Window:SetHidden(value)
		self.UI.Visible = not value
		if value and not _g.no_hide_handles then
			_g.MouseFilter.Parent = nil
		else
			_g.MouseFilter.Parent = (self.NeedsMouse and self.Focused) and workspace.CurrentCamera or nil
		end
	end
	
	function Window:CaptureMouse()
		if self.Focused then
			game.Selection:Set({})
			_g.plugin:Activate(true)
			_g.MouseFilter.Parent = self.UI.Visible and workspace.CurrentCamera or nil

			local releaseFocusFunc = function() 
				self:ReleaseFocus()
			end

			self.SelChangedCon = game.Selection.SelectionChanged:Connect(releaseFocusFunc)
			self.DeactiveCon = _g.plugin.Deactivation:Connect(releaseFocusFunc)
			---------------------------------------------

			if self.OnMouseDown then
				self.MouseDownCon = _g.Mouse.Button1Down:Connect(self.OnMouseDown)
			end

			task.spawn(function()
				if _g.chs:GetCanUndo() or _g.chs:GetCanRedo() then
					_g.ResetUndoRedo()
				end
			end)
		end
	end
	
	function Window:ReleaseMouse(next_window)
		self.SelChangedCon:Disconnect()
		self.SelChangedCon = nil

		self.DeactiveCon:Disconnect()
		self.DeactiveCon = nil

		if self.MouseDownCon then
			self.MouseDownCon:Disconnect()
			self.MouseDownCon = nil
		end

		if next_window == nil or not next_window.NeedsMouse then
			_g.plugin:Deactivate()
			_g.MouseFilter.Parent = nil
			_g.Mouse.Icon = ""

			task.spawn(function()
				_g.ResetUndoRedo()
			end)
		end
	end
	
	function Window:SetMouseEnabled(value)
		self.MouseEnabled = value
		if self.Focused then
			if value and self.SelChangedCon == nil then
				self:CaptureMouse()
			elseif not value and self.SelChangedCon then
				self:ReleaseMouse()
			end
		end
	end

	function Window:GetFocus()
		if _g.CurrentWindowFocused == self then return end

		if self.ChildModal then
			self.ChildModal:GetFocus()
		elseif self.PaletteParent then
			self.PaletteParent:GetFocus()
		else
			if _g.CurrentWindowFocused then
				_g.CurrentWindowFocused:ReleaseFocus(self)
			end
			self:SetHidden(false)
			self:_MorphWindowBasedOnFocus(true)
			_g.CurrentWindowFocused = self
			
			if self.OnFocusGained then
				self.OnFocusGained()
			end

			if self.NeedsMouse and self.MouseEnabled then
				self:CaptureMouse()
			end
		end
	end

	function Window:ReleaseFocus(next_window)
		if _g.CurrentWindowFocused ~= self then return end

		_g.CurrentWindowFocused = nil
		self.Focused = false

		if self.OnFocusLost then
			self.OnFocusLost()
		end

		self:SetHidden(false)
		self:_MorphWindowBasedOnFocus(false)

		if self.NeedsMouse and self.MouseEnabled then
			self:ReleaseMouse(next_window)
		end
	end
end

do
	local iniDragPosition = nil

	function Window:WindowDragBegin(titleBar, ini_pos)
		local absPos = self.ScreenGui.Frame.AbsolutePosition
		self.ScreenGui.Frame.AnchorPoint = Vector2.new(0, 0)
		self.ScreenGui.Frame.Position = UDim2.new(0, absPos.X, 0, absPos.Y)

		iniDragPosition = titleBar.Parent.Position
	end
	function Window:WindowDragChanged(titleBar, changed)
		titleBar.Parent.Position = UDim2.new(0, iniDragPosition.X.Offset + changed.X, 0, iniDragPosition.Y.Offset + changed.Y)
	end
	function Window:WindowDragEnded(titleBar)
		
	end
end

do
	local Mouse = _g.Mouse

	local iniResizeSize = nil
	local changeX = {Right = 1, BottomRight = 1, TopRight = 1, Left = -1, BottomLeft = -1, TopLeft = -1}
	local changeY = {BottomRight = 1, Bottom = 1, BottomLeft = 1, Top = -1, TopRight = -1, TopLeft = -1}
	
	function Window:SetSize(x, y)
		self.UI.Size = UDim2.new(0, x, 0, y)
	end

	function Window:ResizeHoverBegan(sizer)
		if not self.Focused then return end

		if string.find(sizer.Name, "Top") then
			_g.Themer:QuickTween(self.UI.Border.TopHover, 5 * _g.Themer.QUICK_TWEEN, {BackgroundTransparency = 0}, true)
		elseif string.find(sizer.Name, "Bottom") then
			_g.Themer:QuickTween(self.UI.Border.BottomHover, 5 * _g.Themer.QUICK_TWEEN, {BackgroundTransparency = 0}, true)
		end

		if string.find(sizer.Name, "Left") then
			_g.Themer:QuickTween(self.UI.Border.LeftHover, 5 * _g.Themer.QUICK_TWEEN, {BackgroundTransparency = 0}, true)
		elseif string.find(sizer.Name, "Right") then
			_g.Themer:QuickTween(self.UI.Border.RightHover, 5 * _g.Themer.QUICK_TWEEN, {BackgroundTransparency = 0}, true)
		end
	end
	function Window:ResizeHoverEnded(sizer)
		_g.Themer:QuickTween(self.UI.Border.TopHover, 5 * _g.Themer.QUICK_TWEEN, {BackgroundTransparency = 1})
		_g.Themer:QuickTween(self.UI.Border.BottomHover, 5 * _g.Themer.QUICK_TWEEN, {BackgroundTransparency = 1})
		_g.Themer:QuickTween(self.UI.Border.LeftHover, 5 * _g.Themer.QUICK_TWEEN, {BackgroundTransparency = 1})
		_g.Themer:QuickTween(self.UI.Border.RightHover, 5 * _g.Themer.QUICK_TWEEN, {BackgroundTransparency = 1})
	end

	function Window:ResizeBegan(sizer)
		local frame = sizer.Parent.Parent
		iniResizeSize = frame.Size

		if not self.Focused then return end

		local absPos = self.ScreenGui.Frame.AbsolutePosition
		self.ScreenGui.Frame.AnchorPoint = Vector2.new(0, 0)
		self.ScreenGui.Frame.Position = UDim2.new(0, absPos.X, 0, absPos.Y)

		if sizer.Name == "Top" or sizer.Name == "TopRight" then
			frame.AnchorPoint = Vector2.new(0, 1)
			frame.Position = UDim2.new(0, frame.Position.X.Offset, 0, frame.Position.Y.Offset + frame.Size.Y.Offset)
		elseif sizer.Name == "Left" or sizer.Name == "BottomLeft" then
			frame.AnchorPoint = Vector2.new(1, 0)
			frame.Position = UDim2.new(0, frame.Position.X.Offset + frame.Size.X.Offset, 0, frame.Position.Y.Offset)
		elseif sizer.Name == "TopLeft" then
			frame.AnchorPoint = Vector2.new(1, 1)
			frame.Position = UDim2.new(0, frame.Position.X.Offset + frame.Size.X.Offset, 0, frame.Position.Y.Offset + frame.Size.Y.Offset)
		end
	end
	function Window:ResizeChanged(sizer, changed)
		if not self.Focused then return end

		local frame = sizer.Parent.Parent

		local xChange = changed.X
		local yChange = changed.Y
		if self.WindowData.ResizeIncrement and self.WindowData.ResizeIncrement.X > 0 then
			xChange = _g.round(xChange, self.WindowData.ResizeIncrement.X)
		end
		if self.WindowData.ResizeIncrement and self.WindowData.ResizeIncrement.Y > 0 then
			yChange = _g.round(yChange, self.WindowData.ResizeIncrement.Y)
		end

		local finalX = iniResizeSize.X.Offset + xChange * (changeX[sizer.Name] ~= nil and changeX[sizer.Name] or 0)
		if finalX < self.MinSize[1] then
			finalX = self.MinSize[1]
		end 
		local finalY = iniResizeSize.Y.Offset + yChange * (changeY[sizer.Name] ~= nil and changeY[sizer.Name] or 0)
		if finalY < self.MinSize[2] then
			finalY = self.MinSize[2]
		end 

		sizer.Parent.Parent.Size = UDim2.new(0, finalX, 0, finalY)
	end
	function Window:ResizeEnded(sizer)
		if not self.Focused then return end

		local frame = sizer.Parent.Parent

		if frame.AnchorPoint.X == 1 then
			frame.AnchorPoint = Vector2.new(0, frame.AnchorPoint.Y)
			frame.Position = UDim2.new(0, frame.Position.X.Offset - frame.Size.X.Offset, 0, frame.Position.Y.Offset)
		end
		if frame.AnchorPoint.Y == 1 then
			frame.AnchorPoint = Vector2.new(0, 0)
			frame.Position = UDim2.new(0, frame.Position.X.Offset, 0, frame.Position.Y.Offset - frame.Size.Y.Offset)
		end
	end
end

return Window
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
				<Item class="ModuleScript" referent="RBX933B1FAD0BF54814889BF63C929C216E">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">WindowData</string>
						<string name="ScriptGuid">{7EB5D6EC-6D37-4F96-BCB0-55273C89E910}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("Object")
local WindowData = super:new()

function WindowData:new(title, Contents)
	local ctor = super:new(title)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if title then
		ctor.title = title
		ctor.img = nil
		ctor.Buttons = {SmallClose = nil, Close = true, Hide = nil, Max = nil}
		ctor.Contents = Contents
		ctor.MenuBar = nil
		ctor.IsPalette = false
		ctor.NeedsMouse = false
	end

	return ctor
end

return WindowData
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
			</Item>
			<Item class="Folder" referent="RBX6D438DF74F3E4432BD4220985FD469F9">
				<Properties>
					<BinaryString name="AttributesSerialize"></BinaryString>
					<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
					<bool name="DefinesCapabilities">false</bool>
					<string name="Name">GuiElement</string>
					<int64 name="SourceAssetId">-1</int64>
					<BinaryString name="Tags"></BinaryString>
				</Properties>
				<Item class="ModuleScript" referent="RBXD904213C445E48FB91EDD01215C7E930">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">Radio</string>
						<string name="ScriptGuid">{759EDDDD-411A-4A92-90C5-1DD878DF1CC5}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("GuiElement")
local Radio = super:new()

function Radio:new(UI, default, changed)
	local ctor = super:new(UI)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor._options = {}
		ctor._changed = changed
		ctor.Value = nil

		for _, but in pairs(UI:GetChildren()) do
			if but.ClassName == "ImageButton" then
				ctor._options[but.Name] = but
				but.LabelArea.Size = UDim2.new(0, 6*#but.LabelArea.Label.Text, 1, 0)

				local setter = function() Radio.Set(ctor, but.Name, true) end
				_g.GuiLib:AddInput(but, {click = {func = setter}})
				_g.GuiLib:AddInput(but.LabelArea, {click = {func = setter}})

				ctor:AddPaintedItem(but.BG_Off.UIStroke, {Color = "second"})
				ctor:AddPaintedItem(but.BG_On, {BackgroundColor3 = "main"})
				ctor:AddPaintedItem(but.LabelArea.Label, {TextColor3 = "main"})
			end
		end

		Radio.Set(ctor, default)
	end

	return ctor
end

function Radio:Set(value, clicked)
	if self.Value == value then return end

	for nm, but in pairs(self._options) do
		but.BG_Off.Visible = not (nm == value)
		but.BG_On.Visible = (nm == value)
	end
	self.Value = value

	if clicked and self._changed then
		self._changed(value)
	end
end

return Radio
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
				<Item class="ModuleScript" referent="RBX6DB229B70475401BA7B3803D23310F93">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">GuiElement</string>
						<string name="ScriptGuid">{AD1B822C-9F05-4630-84F8-0F39C70C2252}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("Object")
local GuiElement = super:new()

function GuiElement:new(UI)
	local ctor = super:new(UI)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor.UI = UI
		
		getfenv(0)[UI.Name] = ctor
		getfenv(0).Win.g_e[UI.Name] = ctor
	end

	return ctor
end

return GuiElement
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
				<Item class="ModuleScript" referent="RBX99DF6993821B4DD888BEBF3920D2E474">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">Tabs</string>
						<string name="ScriptGuid">{9AD170C8-C3BB-4806-89C1-A945DD673EB5}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("GuiElement")
local Tabs = super:new()

function Tabs:new(UI, default, changed)
	local ctor = super:new(UI)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor._tabs = {}
		ctor._changed = changed and changed or _g.BLANK_FUNC
		ctor.CurrentTab = nil

		for _, but in pairs(UI.Tabs:GetChildren()) do
			if but.ClassName == "ImageButton" then
				ctor._tabs[but.Name] = but
				
				_g.GuiLib:AddInput(but, {click = {func = function() Tabs.ShowTab(ctor, but.Name, true) end}})
				ctor:AddPaintedItem(but.SelectedInd, {BackgroundColor3 = "main"})
				ctor:AddPaintedItem(but.Label, {TextColor3 = "main"})
			end
		end
		Tabs.ShowTab(ctor, default)
	end

	return ctor
end

function Tabs:ShowTab(tabName, clicked)
	if self.CurrentTab == tabName then return end

	for nm, tab in pairs(self._tabs) do
		local comp = nm == tabName
		self.UI[nm].Visible = comp
		tab.SelectedInd.BackgroundTransparency = comp and 0 or 1
	end
	self.CurrentTab = tabName

	if clicked then
		self._changed(tabName)
	end
end

return Tabs
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
				<Item class="ModuleScript" referent="RBX9E25D53AE4304EEC856E8890937D9321">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">Check</string>
						<string name="ScriptGuid">{45A5C28D-DE2E-4348-86D1-B740386FD718}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("GuiElement")
local Check = super:new()

function Check:new(UI, default, changed)
	local ctor = super:new(UI)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor._changed = changed
		ctor.Value = default
		ctor.Enabled = true

		UI.LabelArea.Size = UDim2.new(0, _g.GetTextSize(UI.LabelArea.Label), 1, 0)
		Check.Set(ctor, default)

		local setter = function() if not ctor.Enabled then return end Check.Set(ctor, not ctor.Value, true) end
		_g.GuiLib:AddInput(UI, {click = {func = setter}})
		_g.GuiLib:AddInput(UI.LabelArea, {click = {func = setter}})

		ctor:AddPaintedItem(UI.BG_Check, {BackgroundColor3 = "main"})
		ctor:AddPaintedItem(UI.BG_Check.Frame, {BackgroundColor3 = "bg"})
		ctor:AddPaintedItem(UI.BG_Uncheck.UIStroke, {Color = "second"})
		ctor:AddPaintedItem(UI.None, {BackgroundColor3 = "third"})
		ctor:AddPaintedItem(UI.LabelArea.Label, {TextColor3 = "main"})
	end

	return ctor
end

function Check:SetEnabled(val)
	self.Enabled = val
	
	self:SetItemPaint(self.UI.BG_Uncheck.UIStroke, {Color = val and "second" or "third"}, _g.Themer.QUICK_TWEEN)
	self:SetItemPaint(self.UI.BG_Check, {BackgroundColor3 = val and "main" or "third"}, _g.Themer.QUICK_TWEEN)
	self:SetItemPaint(self.UI.LabelArea.Label, {TextColor3 = val and "main" or "third"}, _g.Themer.QUICK_TWEEN)
	
	self:Set(self.Value)
end

function Check:Set(value, clicked)
	if value == nil then
		self.UI.None.Visible = true
		self.UI.BG_Check.Visible = false
		self.UI.BG_Uncheck.Visible = true
	else
		self.UI.None.Visible = false
		self.UI.BG_Check.Visible = value
		self.UI.BG_Uncheck.Visible = not value
	end
	self.Value = value

	if clicked and self._changed then
		self._changed(value)
	end
end

return Check
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
				<Item class="ModuleScript" referent="RBX3BF23AA1F5C24068A173A8B51D4C2832">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">ValueLabel</string>
						<string name="ScriptGuid">{3DB82121-E0FE-4EE3-B71A-DCEF676DA78D}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("GuiElement")
local ValueLabel = super:new()

function ValueLabel:new(UI, default, noNil)
	local ctor = super:new(UI)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor.noNil = noNil
		ctor.Value = nil
		
		ValueLabel.Set(ctor, default)

		ctor:AddPaintedItem(UI, {TextColor3 = "main"})
		ctor:AddPaintedItem(UI.Label, {TextColor3 = "main"})
	end

	return ctor
end

function ValueLabel:Set(value)
	if type(value) == "table" then
		self.UI.Label.Text = "< varied >"
	else
		self.UI.Label.Text = value ~= nil and tostring(value) or (self.noNil and "< varied >" or "< none >")
	end
	self.UI.Label.Size = UDim2.new(0, 15*#self.UI.Label.Text, 1, 0)

	self.Value = value
end

return ValueLabel
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
				<Item class="ModuleScript" referent="RBXD8FBF83AD1394D2FA05B70AA27B97570">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">ColorInput</string>
						<string name="ScriptGuid">{96C62371-5438-45BA-8C62-E8A2D5E40930}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("GuiElement")
local ColorInput = super:new()

function ColorInput:new(UI, default, changed)
	local ctor = super:new(UI and UI or nil)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor._changed = changed

		ctor.Value = default

		UI.ColorDisplay.BackgroundColor3 = default ~= nil and default or Color3.new(0, 0, 0)
		UI.Frame.Input.Text = default ~= nil and math.floor(default.r * 255)..", "..math.floor(default.g * 255)..", "..math.floor(default.b * 255) or "< varied >"

		UI.Frame.Input.FocusLost:connect(function() ColorInput.SetColor(ctor, UI.Frame.Input.Text, true) end)
	end

	return ctor
end

function hex2rgb(hex)
	if #hex < 6 then return end
	
	hex = hex:gsub("#","")
	return tonumber("0x"..hex:sub(1,2)), tonumber("0x"..hex:sub(3,4)), tonumber("0x"..hex:sub(5,6))
end
function str2rgb(str)
	str = str:gsub("%s+", "")
	local vals = {}
	local get,_ = string.find(str, ",")

	while #str > 0 and get do
		local getNum = tonumber(string.sub(str, 1, get - 1))
			if getNum == nil then return nil end
			if getNum > 255 then getNum = 255 end
			if getNum < 0 then getNum = 0 end
			
		table.insert(vals, getNum)
		str = string.sub(str, get + 1)
		get = string.find(str, ",")
		if get == nil then
			get = #str + 1
		end
	end

	return vals[1], vals[2], vals[3]
end

function ColorInput:SetColor(text, clicked)
	if text == nil then
		self.Value = nil
		self.UI.ColorDisplay.BackgroundColor3 = Color3.new(0, 0, 0)
		self.UI.Frame.Input.Text = "< varied >"
		return
	end

	local r, g, b = hex2rgb(text)
	if r and g and b then
		self.Value = Color3.fromRGB(r, g, b)
		self.UI.ColorDisplay.BackgroundColor3 = self.Value
	else
		r, g, b = str2rgb(text)
		if r and g and b then
			self.Value = Color3.fromRGB(r, g, b)
			self.UI.ColorDisplay.BackgroundColor3 = self.Value
		else
			self.UI.ColorDisplay.BackgroundColor3 = self.Value
		end
	end
	self.UI.Frame.Input.Text = math.floor(self.Value.r * 255)..", "..math.floor(self.Value.g * 255)..", "..math.floor(self.Value.b * 255)

	if clicked and self._changed then
		self._changed(value)
	end
end

return ColorInput
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
				<Item class="Folder" referent="RBX4F5ECDC20FA04C82AD0A8D2144636899">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<string name="Name">InputBox</string>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
					<Item class="ModuleScript" referent="RBX5242387951754F0684876ECBC2408A77">
						<Properties>
							<BinaryString name="AttributesSerialize"></BinaryString>
							<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
							<bool name="DefinesCapabilities">false</bool>
							<Content name="LinkedSource"><null></null></Content>
							<string name="Name">ColorInput</string>
							<string name="ScriptGuid">{A9D4D443-A122-4FA3-80BC-ABDC36787CFB}</string>
							<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("InputBox")
local ColorInput = super:new()

function ColorInput:new(UI, default, changed, Window)
	local ctor = super:new(UI, default, changed)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		UI.Frame.Input.Text = ColorInput.Process(ctor, default)
		
		_g.GuiLib:AddInput(UI.Frame.Input, {focus_lost = {
			func = function() ColorInput.Set(ctor, UI.Frame.Input.Text, true) end
		}})
		_g.GuiLib:AddInput(UI.ColorDisplay, {click = {func = function()
			Window:OpenModal(_g.Windows.ColorPicker, {ColorInput = ctor})
		end}})
	end

	return ctor
end

function ColorInput:Process(input)
	if input == nil then
		self.Value = nil
		self.UI.ColorDisplay.BackgroundColor3 = Color3.new(0, 0, 0)
		return "-"
	end

	if typeof(input) == "Color3" then
		self.Value = input
		self.UI.ColorDisplay.BackgroundColor3 = self.Value
	else
		local r, g, b = _g.hex2rgb(input)
		if r and g and b then
			self.Value = Color3.fromRGB(r, g, b)
			self.UI.ColorDisplay.BackgroundColor3 = self.Value
		else
			local vals = _g.csvToNumberTable(input)
			local r, g, b = vals[1], vals[2], vals[3]
			if r and g and b then
				r, g, b = math.clamp(r, 0, 255), math.clamp(g, 0, 255), math.clamp(b, 0, 255)
				self.Value = Color3.fromRGB(r, g, b)
				self.UI.ColorDisplay.BackgroundColor3 = self.Value
			else
				self.UI.ColorDisplay.BackgroundColor3 = self.Value
			end
		end
	end

	return math.floor(self.Value.r * 255)..", "..math.floor(self.Value.g * 255)..", "..math.floor(self.Value.b * 255)
end

return ColorInput
]]></ProtectedString>
							<int64 name="SourceAssetId">-1</int64>
							<BinaryString name="Tags"></BinaryString>
						</Properties>
					</Item>
					<Item class="ModuleScript" referent="RBXFD7E802CBE1E400D9DAEBB7FD4CE397E">
						<Properties>
							<BinaryString name="AttributesSerialize"></BinaryString>
							<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
							<bool name="DefinesCapabilities">false</bool>
							<Content name="LinkedSource"><null></null></Content>
							<string name="Name">InputBox</string>
							<string name="ScriptGuid">{2B2D1D47-B7C1-42B0-BE4F-4EF5BCEAE1F8}</string>
							<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("GuiElement")
local InputBox = super:new()

function InputBox:new(UI, default, changed)
	local ctor = super:new(UI)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor._changed = changed and changed or _g.BLANK_FUNC
		ctor.Value = default
		ctor.Enabled = true

		ctor.OldText = "-"
		
		if UI.ClassName == "TextLabel" then
			ctor.label = UI
			local font = _g.GetTextSize(UI)
			UI.Size = UDim2.new(0, font + 4, 0, 8)
			ctor:AddPaintedItem(UI, {TextColor3 = "main"})
		end
		ctor:AddPaintedItem(UI.Frame.BG, {BackgroundColor3 = "bg"})
		ctor:AddPaintedItem(UI.Frame.BG.UIStroke, {Color = "second"})
		ctor:AddPaintedItem(UI.Frame.Input, {TextColor3 = "text"})
	end

	return ctor
end

function InputBox:Process(input)
	self.Value = input
	return input
end

function InputBox:SetEnabled(value)
	self.Enabled = value
	self:SetItemPaint(self.UI.Frame.BG.UIStroke, {Color = value and "second" or "third"}, _g.Themer.QUICK_TWEEN)
	if self.label then
		self:SetItemPaint(self.label, {TextColor3 = value and "main" or "third"}, _g.Themer.QUICK_TWEEN)
	end
end

function InputBox:Set(input, inputted)
	if inputted and not self.Enabled then
		self.UI.Frame.Input.Text = self.OldText
		return
	end
	local process = self:Process(input)
	if type(process) == "number" then
		process = _g.format_number(process)
	end
	self.UI.Frame.Input.Text = process ~= nil and process or "-"
	self.OldText = self.UI.Frame.Input.Text

	if inputted then
		self._changed(self.Value)
	end
end

return InputBox
]]></ProtectedString>
							<int64 name="SourceAssetId">-1</int64>
							<BinaryString name="Tags"></BinaryString>
						</Properties>
					</Item>
					<Item class="ModuleScript" referent="RBX7E93D4ED94B444F5ACA17CE52308E2AC">
						<Properties>
							<BinaryString name="AttributesSerialize"></BinaryString>
							<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
							<bool name="DefinesCapabilities">false</bool>
							<Content name="LinkedSource"><null></null></Content>
							<string name="Name">NumberInput</string>
							<string name="ScriptGuid">{09159400-60CC-4E61-AEC5-7E903CA4BC19}</string>
							<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("InputBox")
local NumberInput = super:new()

function NumberInput:new(UI, default, changed, Bounds)
	local ctor = super:new(UI, default, changed)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		if Bounds == nil then
			ctor.Min = -math.huge
			ctor.Max = math.huge
			ctor.Inc = 1
			ctor.is_int = false
		else
			ctor.Min = Bounds[1]
			ctor.Max = Bounds[2]
			ctor.Inc = Bounds[3]
			ctor.is_int = Bounds[4]
		end

		UI.Frame.Input.Text = NumberInput.Process(ctor, default)
		
		_g.GuiLib:AddInput(UI.Frame.Input, {focus_lost = {
			func = function() NumberInput.Set(ctor, UI.Frame.Input.Text, true) end
		}})
		_g.GuiLib:AddInput(UI.Frame, {scroll = {
			func = function(dir)
				if ctor.Enabled and _g.ClickOff.CurrentGroup == nil and ctor.Value ~= nil and not UI.Frame.Input:IsFocused() then
					local act_inc = _g.Input:ShiftHeld() and ctor.Inc / 5 or ctor.Inc
					NumberInput.Set(ctor, ctor.Value + dir * act_inc, true)
				end
			end,
		}})
	end

	return ctor
end

function NumberInput:Process(input)
	if input == nil then
		self.Value = nil
		return "-"
	end
	if tonumber(input) == nil then return self.Value end

	self.Value = _g.round(math.clamp(tonumber(input), self.Min, self.Max), 0.000001)
	if self.is_int then self.Value = math.floor(self.Value) end
	return self.Value
end

return NumberInput
]]></ProtectedString>
							<int64 name="SourceAssetId">-1</int64>
							<BinaryString name="Tags"></BinaryString>
						</Properties>
					</Item>
					<Item class="ModuleScript" referent="RBXF839202006104C39A1F89B52645F7915">
						<Properties>
							<BinaryString name="AttributesSerialize"></BinaryString>
							<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
							<bool name="DefinesCapabilities">false</bool>
							<Content name="LinkedSource"><null></null></Content>
							<string name="Name">TimeInput</string>
							<string name="ScriptGuid">{252E17D0-0157-4E2E-B257-2754DA09763E}</string>
							<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("InputBox")
local TimeInput = super:new()

function TimeInput:new(UI, default, changed, Bounds)
	local ctor = super:new(UI, default, changed)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		if Bounds == nil then
			ctor.Min = 1
			ctor.Max = _g.MAX_FRAMES
			ctor.Inc = 1
		else
			ctor.Min = Bounds[1]
			ctor.Max = Bounds[2]
			ctor.Inc = Bounds[3]
		end
		ctor.set_fps = nil

		UI.Frame.Input.Text = TimeInput.Process(ctor, default)
		
		_g.GuiLib:AddInput(UI.Frame.Input, {focus_lost = {
			func = function() 
				local getNum = tonumber(UI.Frame.Input.Text)
				if getNum then
					getNum = _g.TimeConvert(tonumber(UI.Frame.Input.Text), "s", "f", ctor:get_fps())
				elseif getNum == nil then
					local len = #UI.Frame.Input.Text
					if string.find(UI.Frame.Input.Text, ":") then
						getNum = _g.TimeConvert(UI.Frame.Input.Text, "t", "f", ctor:get_fps())
					elseif string.sub(UI.Frame.Input.Text, len, len) == "f" then
						getNum = tonumber(string.sub(UI.Frame.Input.Text, 1, len - 1))
					end
				end
				TimeInput.Set(ctor, getNum and getNum or ctor.Value, true) 
			end
		}})
		_g.GuiLib:AddInput(UI.Frame, {scroll = {
			func = function(dir)
				if _g.ClickOff.CurrentGroup == nil and ctor.Value ~= nil and not UI.Frame.Input:IsFocused() then
					TimeInput.Set(ctor, ctor.Value + dir * ctor.Inc, true)
				end
			end,
		}})
	end

	return ctor
end

function TimeInput:get_fps()
	return self.set_fps == nil and _g.current_fps or self.set_fps
end

function TimeInput:Process(input)
	if input == nil then
		self.Value = nil
		return nil
	end

	local getNum = tonumber(input)
	if getNum == nil and string.find(input, ":") then
		getNum = _g.TimeConvert(input, "t", "f", self:get_fps())
	end
	if getNum == nil then
		return self.Value
	end

	self.Value = math.clamp(getNum, self.Min, self.Max)
	return _g.TimeConvert(self.Value, "f", "t", self:get_fps())
end

return TimeInput
]]></ProtectedString>
							<int64 name="SourceAssetId">-1</int64>
							<BinaryString name="Tags"></BinaryString>
						</Properties>
					</Item>
					<Item class="ModuleScript" referent="RBXC3516CDAEBE64E7DBF26090E3BF203E8">
						<Properties>
							<BinaryString name="AttributesSerialize"></BinaryString>
							<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
							<bool name="DefinesCapabilities">false</bool>
							<Content name="LinkedSource"><null></null></Content>
							<string name="Name">AngleInput</string>
							<string name="ScriptGuid">{C56D7110-0702-45C8-9345-B8C05D4D0F97}</string>
							<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("InputBox")
local AngleInput = super:new()

function AngleInput:new(UI, default, changed)
	local ctor = super:new(UI, default, changed)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		UI.Frame.Input.Text = AngleInput.Process(ctor, default)
		
		_g.GuiLib:AddInput(UI.Frame.Input, {focus_lost = {
			func = function() AngleInput.Set(ctor, UI.Frame.Input.Text, true) end
		}})
		_g.GuiLib:AddInput(UI.Frame, {scroll = {
			func = function(dir)
				if _g.ClickOff.CurrentGroup == nil and ctor.Value ~= nil and not UI.Frame.Input:IsFocused() then
					AngleInput.Set(ctor, ctor.Value + dir, true)
				end
			end,
		}})
	end

	return ctor
end

function AngleInput:Process(input)
	if input == nil then
		self.Value = nil
		return nil
	end
	if tonumber(input) == nil then return self.Value end

	local getNum = tonumber(input)
	local neg = getNum < 0 and -1 or 1
	getNum = math.abs(getNum)
	getNum = (getNum - 360 * math.floor(getNum/360)) * neg
	self.Value = getNum

	return getNum
end

return AngleInput
]]></ProtectedString>
							<int64 name="SourceAssetId">-1</int64>
							<BinaryString name="Tags"></BinaryString>
						</Properties>
					</Item>
					<Item class="ModuleScript" referent="RBX63E262ECC57C4581A937D5FDEB52F325">
						<Properties>
							<BinaryString name="AttributesSerialize"></BinaryString>
							<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
							<bool name="DefinesCapabilities">false</bool>
							<Content name="LinkedSource"><null></null></Content>
							<string name="Name">TextInput</string>
							<string name="ScriptGuid">{E96FC291-79F3-408B-8D9D-D6EDE8599643}</string>
							<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("InputBox")
local TextInput = super:new()

function TextInput:new(UI, default, changed, MaxLength)
	local ctor = super:new(UI, default, changed)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		if MaxLength == nil then
			ctor.MaxLength = math.huge
		else
			ctor.MaxLength = MaxLength
		end
		ctor.TrimWhitespace = false

		UI.Frame.Input.Text = TextInput.Process(ctor, default)
		_g.GuiLib:AddInput(UI.Frame.Input, {focus_lost = {
			func = function() TextInput.Set(ctor, UI.Frame.Input.Text, true) end
		}})
	end

	return ctor
end

function TextInput:Process(input)
	if input == nil then
		self.Value = nil
		return "-"
	end

	input = tostring(input)
	self.Value = #input <= self.MaxLength and input or string.sub(input, 1, self.MaxLength)
	if self.TrimWhitespace then
		self.Value = self.Value:gsub("^%s*(.-)%s*$", "%1")
	end
	return self.Value
end

return TextInput
]]></ProtectedString>
							<int64 name="SourceAssetId">-1</int64>
							<BinaryString name="Tags"></BinaryString>
						</Properties>
					</Item>
					<Item class="ModuleScript" referent="RBXF9B07DB5231B44A4B1CB221652BF94FB">
						<Properties>
							<BinaryString name="AttributesSerialize"></BinaryString>
							<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
							<bool name="DefinesCapabilities">false</bool>
							<Content name="LinkedSource"><null></null></Content>
							<string name="Name">ListInput</string>
							<string name="ScriptGuid">{79E69E18-80C9-427B-815A-E59383B72379}</string>
							<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("InputBox", "MoonScroll")
local ListInput = super:new()

ListInput.MAX_ITEMS = 6

function ListInput:new(UI, default, changed, Options)
	local ctor = super:new(UI, default, changed)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor._options = Options
		ctor._ItemTemplate = _g.new_ui.ListItem
		ctor.ScrollList = MoonScroll:new(UI.List, ctor._ItemTemplate.Size.Y.Offset)
		ctor.CurrentId = nil

		ListInput.SetList(ctor, Options)
		ListInput.Set(ctor, default, false)

		ctor:AddPaintedItem(UI.List.UIStroke, {Color = "second"})
		ctor:AddPaintedItem(UI.Frame.DownArrow.Arrow, {TextColor3 = "text"})
		
		_g.GuiLib:AddInput(UI.Frame, {
			click = {
				func = function()
					if #ctor._options == 0 or not ctor.Enabled then ctor.ScrollList.UI.Visible = false return end
					if ctor.ScrollList.UI.Visible then
						_g.ClickOff._Off()
					else
						ctor.ScrollList.UI.Visible = true
						_g.ClickOff.RegisterUI(UI.Frame, tostring(ctor), function() ctor.ScrollList.UI.Visible = false end)
						_g.ClickOff.RegisterUI(ctor.ScrollList.UI, tostring(ctor), function() ctor.ScrollList.UI.Visible = false end)
					end
				end,
			},
			scroll = {
				func = function(dir)
					if _g.ClickOff.CurrentGroup == nil then
						for ind, opt in pairs(ctor._options) do
							if ctor.Value == nil then ctor.Value = ctor._options[#ctor._options][2] end
							if ctor.Value == opt[2] then
								local targetInd = ind - dir
								if targetInd <= 0 then
									targetInd = #ctor._options
								elseif targetInd > #ctor._options then
									targetInd = 1
								end
								ListInput.Set(ctor, ctor._options[targetInd][1], true)
								break
							end
						end
					end
				end,
			},
		})
	end

	return ctor
end

function ListInput:SetEnabled(value)
	super.SetEnabled(self, value)
	self:SetItemPaint(self.UI.List.UIStroke, {Color = value and "second" or "third"})
end

function ListInput:Process(input)
	for _, opt in pairs(self._options) do
		if opt[1] == input then
			self.CurrentId = opt[1]
			self.Value = opt[2]
			return self.ScrollList.Canvas["_"..tostring(opt[1])].Label.Text
		end
	end
	self.CurrentId = nil
	self.Value = nil
	return nil
end

function ListInput:SetList(Options)
	if self.ScrollList.UI.Visible then
		_g.ClickOff._Off()
	end
	self._options = Options

	for _, ItemGui in pairs(self.ScrollList.Canvas:GetChildren()) do
		if ItemGui.ClassName == self._ItemTemplate.ClassName then
			self:RemovePaintedItem(ItemGui)
			self:RemovePaintedItem(ItemGui.Label)
			ItemGui:Destroy()
		end
	end

	local count = 0
	for num, opt in pairs(self._options) do
		local NewItem = self._ItemTemplate:Clone()
		NewItem.Name = "_"..tostring(opt[1])
		NewItem.LayoutOrder = num
		NewItem.Label.Text = typeof(opt[2]) == "EnumItem" and opt[2].Name or tostring(opt[2])
		NewItem.Parent = self.ScrollList.Canvas
		_g.GuiLib:AddInput(NewItem, {click = {func = function() 
			self:Set(opt[1], true) 
			_g.ClickOff._Off() 
		end}})
		count = count + 1

		self:AddPaintedItem(NewItem, {BackgroundColor3 = "bg"})
		self:AddPaintedItem(NewItem.Label, {TextColor3 = "text"})
	end

	self.ScrollList.UI.Size = UDim2.new(0, self.UI.Frame.Size.X.Offset - 2, 0, count > ListInput.MAX_ITEMS and 18 * ListInput.MAX_ITEMS or 18 * count)
	self.ScrollList:SetLineCount(count)
	self:Set(nil, false)
end

return ListInput
]]></ProtectedString>
							<int64 name="SourceAssetId">-1</int64>
							<BinaryString name="Tags"></BinaryString>
						</Properties>
					</Item>
					<Item class="ModuleScript" referent="RBX9120540B24BE4E6D9EC660FDD739ED9F">
						<Properties>
							<BinaryString name="AttributesSerialize"></BinaryString>
							<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
							<bool name="DefinesCapabilities">false</bool>
							<Content name="LinkedSource"><null></null></Content>
							<string name="Name">InstanceInput</string>
							<string name="ScriptGuid">{A20CC3DA-19ED-4785-A444-2FF5A31E0338}</string>
							<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("GuiElement", "ValueLabel", "Button")
local InstanceInput = super:new()

function InstanceInput:new(UI, default, changed)
	local ctor = super:new(UI, default, changed)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor._changed = changed
		ctor.Value = default
		ctor.Enabled = true
		ctor.val_label = ValueLabel:new(UI.Current)
		ctor.set_but = Button:new(UI.Set)
		
		ctor.val_label:Set(InstanceInput.Process(ctor, default))

		ctor.set_but.OnClick = function()
			local target = _g.first_sel()
			if target == nil then target = _g.NIL_VALUE end
			InstanceInput.Set(ctor, target, true)
		end
	end

	return ctor
end

function InstanceInput:SetEnabled(val)
	self.Enabled = val
	self.set_but:SetEnabled(val)
end

function InstanceInput:Set(input, inputted)
	if inputted and not self.Enabled then
		return
	end
	self.val_label:Set(self:Process(input))
	if inputted then
		self._changed(self.Value)
	end
end

function InstanceInput:Process(input)
	if input == nil then
		self.Value = nil
		return "< varied >"
	end
	self.Value = input
	return input ~= _g.NIL_VALUE and tostring(input) or "< nil >"
end

return InstanceInput
]]></ProtectedString>
							<int64 name="SourceAssetId">-1</int64>
							<BinaryString name="Tags"></BinaryString>
						</Properties>
					</Item>
					<Item class="ModuleScript" referent="RBX1477E124DF9A48F8B1ED96E740F91709">
						<Properties>
							<BinaryString name="AttributesSerialize"></BinaryString>
							<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
							<bool name="DefinesCapabilities">false</bool>
							<Content name="LinkedSource"><null></null></Content>
							<string name="Name">MultiInput</string>
							<string name="ScriptGuid">{5A2410FF-745C-4A9A-A053-A314480FAED1}</string>
							<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("InputBox")
local MultiInput = super:new()

function MultiInput:new(UI, default, changed)
	local ctor = super:new(UI, default, changed)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		UI.Frame.Input.Text = MultiInput.Process(ctor, default)
		UI.Frame.Input.FocusLost:Connect(function() MultiInput.Set(ctor, UI.Frame.Input.Text, true) end)
	end

	return ctor
end

function MultiInput:Process(input)
	if input == nil then
		self.Value = nil
		return "-"
	end

	self.Value = tostring(input)
	self.Value = self.Value:gsub("^%s*(.-)%s*$", "%1")
	return self.Value
end

return MultiInput
]]></ProtectedString>
							<int64 name="SourceAssetId">-1</int64>
							<BinaryString name="Tags"></BinaryString>
						</Properties>
					</Item>
				</Item>
				<Item class="ModuleScript" referent="RBX050D9635379342C6A44195487A19CBCD">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">Graph</string>
						<string name="ScriptGuid">{4787896C-6341-4EB3-B9C7-C161CFCD75BA}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("GuiElement")
local Graph = super:new()

local tween_time = 2 * _g.Themer.QUICK_TWEEN

function Graph:new(UI, default)
	local ctor = super:new(UI)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor.Func = default
		ctor.slider_per = nil
		ctor.Line = UI.Screen.Line
		ctor.Slider = UI.Slider
		ctor.Point = UI.Screen.Point

		Graph.DrawLine(ctor, ctor.Func)
		UI:GetPropertyChangedSignal("AbsoluteSize"):Connect(function()
			Graph.DrawLine(ctor, ctor.Func, true)
		end)
		
		ctor:AddPaintedItem(UI.Frame, {BackgroundColor3 = "bg"})
		ctor:AddPaintedItem(UI.Screen.Point, {BackgroundColor3 = "main"})
		ctor:AddPaintedItem(UI.Screen.X, {BackgroundColor3 = "second"})
		ctor:AddPaintedItem(UI.Screen.X_Top, {BackgroundColor3 = "third"})
		ctor:AddPaintedItem(UI.Screen.Y, {BackgroundColor3 = "second"})
		ctor:AddPaintedItem(UI.Screen.ConstantJump, {BackgroundColor3 = "highlight"})
		ctor:AddPaintedItem(UI.Slider.TimeInd, {BackgroundColor3 = "main"})
		ctor:AddPaintedItem(UI.Slider.TimeInd.Extendo, {BackgroundColor3 = "main"})
		ctor:AddPaintedItem(UI.Slider.TimeInd.Extendo2, {BackgroundColor3 = "main"})
		ctor:AddPaintedItem(UI.Slider.TimeInd.Label, {TextColor3 = "main"})
	end

	return ctor
end

function Graph:DrawLine(func, noTween)
	self.Func = func

	if func == _g.EasingFunctions.Constant then
		func = function()
			return 0
		end
		self.UI.Screen.ConstantJump.Visible = true
	else
		self.UI.Screen.ConstantJump.Visible = false
	end

	local full_x = self.Line.AbsoluteSize.X
	local full_y = self.Line.AbsoluteSize.Y

	local step = math.floor(full_x / 2)
	local prev_point = Vector2.new(0, func(0) * full_y)

	if step > 500 then
		noTween = true
	end
	
	for i = 1, step do
		local eval = func(i/step)
		local next_point = Vector2.new(i/step * full_x, eval * full_y)
		
		local seg_size = math.sqrt((next_point.Y - prev_point.Y) ^ 2 + (next_point.X - prev_point.X)^2)
		local seg_rot_center = math.atan2((next_point.Y - prev_point.Y), (next_point.X - prev_point.X))

		local act_point = Vector2.new((prev_point.X + (seg_size / 2)) + (seg_size / 2)*math.cos(seg_rot_center + math.pi), prev_point.Y + (seg_size / 2)*math.sin(seg_rot_center + math.pi))
		local corrected_pos = prev_point - (act_point - prev_point)
		
		if self.Line:FindFirstChild(tostring(i)) then
			local seg = self.Line:FindFirstChild(tostring(i))
			_g.Themer:QuickTween(seg, noTween and 0 or tween_time, {
				Size = UDim2.new(seg_size / full_x, 0, 0, 1), 
				Rotation = -math.deg(seg_rot_center), 
				Position = UDim2.new(corrected_pos.X / full_x, 0, 1 - corrected_pos.Y / full_y, 0),
			})
		else
			local newSeg = Instance.new("Frame")
			newSeg.Size = UDim2.new(seg_size / full_x, 0, 0, 1) 
			newSeg.Rotation = -math.deg(seg_rot_center)
			newSeg.Position = UDim2.new(corrected_pos.X / full_x, 0, 1 - corrected_pos.Y / full_y, 0)
			self:AddPaintedItem(newSeg, {BackgroundColor3 = "highlight"})

			newSeg.Name = tostring(i)
			newSeg.ZIndex = 5
			newSeg.AnchorPoint = Vector2.new(0, 1)
			newSeg.BorderSizePixel = 0
			newSeg.Parent = self.Line
		end
		
		prev_point = next_point
	end

	if self.Line:FindFirstChild(tostring(step + 1)) then
		for _, seg in pairs(self.Line:GetChildren()) do
			if tonumber(seg.Name) > step then
				self:RemovePaintedItem(seg)
				seg:Destroy()
			end
		end
	end

	self:SetSliderPercent(self.slider_per)
end

function Graph:SetSliderPercent(percent)
	if percent == nil then 
		self.slider_per = nil 
		self.Slider.TimeInd.Visible = false 
		self.Point.Visible = false 
		return
	elseif self.slider_per == nil then
		self.Slider.TimeInd.Visible = true 
		self.Point.Visible = true 
	end

	if percent > 1 then
		percent = 1
	elseif percent < 0 then
		percent = 0
	end
	self.slider_per = percent

	local eval = self.Func(percent)
	self.Slider.TimeInd.Visible = true
	self.Slider.TimeInd.Position = UDim2.new(percent, 0, 1, 0)
	self.Point.Position = UDim2.new(percent, -2, 1 - eval, -3)
	self.Slider.TimeInd.Label.Text = math.floor(eval * 100 + 0.5).."%"
end

return Graph
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
				<Item class="ModuleScript" referent="RBXDE2B1F05B16F4DC8B529BD69126011B5">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<Content name="LinkedSource"><null></null></Content>
						<string name="Name">Slider</string>
						<string name="ScriptGuid">{AFC00F18-4B7D-4322-8E4C-CD3FE00508AB}</string>
						<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("GuiElement")
local Slider = super:new()

function Slider:new(UI, default, vertical, changed, ended)
	local ctor = super:new(UI)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		ctor._changed = changed
		ctor._ended = ended
		ctor._dir = vertical
		ctor._dirAxis = vertical and "Y" or "X"
		
		Slider.Set(ctor, default)
		
		_g.GuiLib:AddInput(UI.Button, {drag = {
			caller_obj = ctor,
			func_start = Slider._DragBegin, func_changed = Slider._DragChanged, func_ended = Slider._DragEnded,
		}})
		
		ctor:AddPaintedItem(UI, {BackgroundColor3 = "third"})
		ctor:AddPaintedItem(UI.Button, {BackgroundColor3 = "second"})
		ctor:AddPaintedItem(UI.Parent.Minus.H, {BackgroundColor3 = "main"})
		ctor:AddPaintedItem(UI.Parent.Plus.H, {BackgroundColor3 = "main"})
		ctor:AddPaintedItem(UI.Parent.Plus.V, {BackgroundColor3 = "main"})
	end

	return ctor
end

do
	local iniDragPosition = nil

	function Slider:_DragBegin(but)
		iniDragPosition = but.Position
		self:_DragChanged(but, {X = 0, Y = 0})
	end
	function Slider:_DragChanged(but, changed)
		local calcPos = iniDragPosition[self._dirAxis].Scale - math.clamp(iniDragPosition[self._dirAxis].Scale + (changed[self._dirAxis] / self.UI.Size[self._dirAxis].Offset), 0, 1)
		but.Position = self._dir and iniDragPosition - UDim2.new(0, 0, calcPos, 0) or iniDragPosition - UDim2.new(calcPos, 0, 0, 0)

		if self._changed then
			self._changed(but.Position[self._dirAxis].Scale)
		end
	end
	function Slider:_DragEnded(but)
		self.Value = but.Position[self._dirAxis].Scale
		if self._ended then
			self._ended(self.Value)
		end
	end
end

function Slider:Set(value)
	self.Value = math.clamp(value, 0, 1)
	self.UI.Button.Position = self._dir and self.UI.Button.Position + UDim2.new(0, 0, -self.UI.Button.Position.Y.Scale + self.Value, 0) 
	or self.UI.Button.Position + UDim2.new(-self.UI.Button.Position.X.Scale + self.Value, 0, 0, 0)
end

return Slider
]]></ProtectedString>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
				</Item>
				<Item class="Folder" referent="RBX2E5F614652BE490FBFC65C2968E28B9E">
					<Properties>
						<BinaryString name="AttributesSerialize"></BinaryString>
						<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
						<bool name="DefinesCapabilities">false</bool>
						<string name="Name">LayerSystem</string>
						<int64 name="SourceAssetId">-1</int64>
						<BinaryString name="Tags"></BinaryString>
					</Properties>
					<Item class="ModuleScript" referent="RBX1F3282776C164E9E86E1D96750D00242">
						<Properties>
							<BinaryString name="AttributesSerialize"></BinaryString>
							<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
							<bool name="DefinesCapabilities">false</bool>
							<Content name="LinkedSource"><null></null></Content>
							<string name="Name">LayerSystem</string>
							<string name="ScriptGuid">{D0A08608-2924-42E2-B443-60599FFB4936}</string>
							<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("GuiElement", "Slider", "MoonScroll", "ItemObject", "Path", "LayerHandler", "PlaybackHandler", "SelectionHandler")
local LayerSystem = super:new()

function LayerSystem:new(UI)
	local ctor = super:new(UI)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if UI then
		do
			ctor.length = _g.DEFAULT_FRAMES
			ctor.Zoom = ctor.length
			ctor.ScrollFrame = 0
			ctor.SliderFrame = 0
			ctor.KeyframeCount = 0
			ctor.FPS = _g.DEFAULT_FPS
			ctor.ExportPriority = "Action"
			ctor.LayerHandler = nil
			ctor.PlaybackHandler = nil
			ctor.SelectionHandler = nil
			ctor.CurrentFile = nil
			ctor.CameraReferencePart = nil
			ctor.LayerScroll = MoonScroll:new(ctor.UI.LayerList.Layers, 21)
			ctor.NoFile = UI.Parent.NoFile
			ctor.export_hook = _g.BLANK_FUNC
			ctor.AddPoseCallback = _g.BLANK_FUNC
			ctor.AddMoreCallback = _g.BLANK_FUNC
			ctor.NudgeTICallback = _g.BLANK_FUNC
			ctor.is_on_pose = false
			ctor.split_size = 3

			ctor.FileCreated = nil

			ctor.LayerList = ctor.UI.LayerList; ctor.MoveLine = ctor.UI.MoveLine; ctor.Timeline = ctor.UI.Timeline; ctor.ScrollBar = ctor.UI.Timeline.BottomSec.ScrollBar; ctor.Scalable = ctor.UI.Timeline.Frame.FrameRegion.Scalable
			ctor.Layers = ctor.Scalable.LayerFrame.Layers
			ctor.TimeTickTemplate = ctor.Scalable.TickFrame.Tick; ctor.TimeTickTemplate.Parent = nil
			ctor.TimeGuideTemplate = ctor.Scalable.Guides.Guide; ctor.TimeGuideTemplate.Parent = nil
			
			ctor.MoveTick = ctor.Scalable.MoveTick; ctor.MoveTick.Visible = false
			ctor.OffsetTick = ctor.Scalable.OffsetTick; ctor.OffsetTick.Visible = false
			
			ctor.AddPose = ctor.Scalable.Line.AddPose
			
			ctor:AddPaintedItem(ctor.MoveTick, {TextColor3 = "main"})
			ctor:AddPaintedItem(ctor.OffsetTick, {TextColor3 = "main"})
			
			ctor.ZoomSlider = Slider:new(
				ctor.UI.LayerList.BottomSec.Zoom.Slider,
				0, false, 
				function(val) LayerSystem.SetZoomPercentage(ctor, val, true) end, 
				function(val) LayerSystem.SetZoomFrames(ctor, ctor.Zoom) end
			)
			ctor.LayerHandler = LayerHandler:new(ctor)
			ctor.PlaybackHandler = PlaybackHandler:new(ctor)
			ctor.SelectionHandler = SelectionHandler:new(ctor)
			
			_g.GuiLib:AddInput(ctor.LayerList.BottomSec.Zoom, {scroll = {
				func = function(dir)
					if not _g.Input:ModifierHeld() then
						LayerSystem.SetZoomByFrames(ctor, -dir * (ctor.Zoom / 10))
					end
				end,
			}})
			
			_g.GuiLib:AddInput(ctor.ScrollBar, {scroll = {
				func = function(dir)
					if not _g.Input:ModifierHeld() then
						LayerSystem.SetScrollByFrames(ctor, dir)
					end
				end,
			}})
			
			_g.GuiLib:AddInput(ctor.Scalable.Line.Drag, {drag = {
				caller_obj = ctor, render_loop = true,
				func_start = LayerSystem._SliderDragBegin, func_changed = LayerSystem._SliderDragChanged, func_ended = LayerSystem._SliderDragEnded,
			}})
			_g.GuiLib:AddInput(ctor.Timeline.TopDecor, {drag = {
				caller_obj = ctor, render_loop = true,
				func_start = LayerSystem._TickFrameDragBegin, func_changed = LayerSystem._TickFrameDragChanged, func_ended = LayerSystem._SliderDragEnded,
			}})
			
			_g.GuiLib:AddInput(ctor.ScrollBar.Bar, {drag = {
				caller_obj = ctor,
				func_start = LayerSystem._ScrollDragBegin, func_changed = LayerSystem._ScrollDragChanged,
			}})
			_g.GuiLib:AddInput(ctor.ScrollBar.Bar.Start, {drag = {
				caller_obj = ctor,
				func_start = LayerSystem._MinimapZoomBegin, func_changed = LayerSystem._ZoomLeftChanged,
			}})
			_g.GuiLib:AddInput(ctor.ScrollBar.Bar.End, {drag = {
				caller_obj = ctor,
				func_start = LayerSystem._MinimapZoomBegin, func_changed = LayerSystem._ZoomRightChanged,
			}})
			
			_g.GuiLib:AddInput(ctor.Timeline, {drag = {
				caller_obj = ctor, render_loop = true, mouse_but = Enum.UserInputType.MouseButton3,
				func_start = LayerSystem._PanBegin, func_changed = LayerSystem._PanChanged, func_ended = LayerSystem._PanEnd
			}})
			_g.GuiLib:AddInput(ctor.LayerList, {drag = {
				caller_obj = ctor, render_loop = true, mouse_but = Enum.UserInputType.MouseButton3,
				func_start = LayerSystem._PanBegin, func_changed = LayerSystem._PanChanged, func_ended = LayerSystem._PanEnd
			}})
			
			_g.GuiLib:AddInput(ctor.LayerList.TopDecor.Resize, {drag = {
				caller_obj = ctor,
				func_start = LayerSystem._ResizeDragBegin, func_changed = LayerSystem._ResizeDragChanged,
			}})

			LayerSystem.SetTimelineLength(ctor, ctor.length)
		end
		
		do
			ctor._step = _g.run_serv.RenderStepped
			ctor._scrollBoundsEvent = nil
			ctor._scrollBoundsFrm = 0
			ctor._scrollBoundsRes = 1
			ctor._scrollBoundsDir = nil
			ctor._scrollBoundsY = 0
			ctor._scrollBoundsYmax = 0

			ctor._scrollBounds = function(step)
				local scalable_pos = ctor.Scalable.Parent.AbsolutePosition.X
				local scalable_size = ctor.Scalable.Parent.AbsoluteSize.X

				local timeline_pos = ctor.Layers.AbsolutePosition.Y
				local timeline_size = ctor.Layers.AbsoluteSize.Y

				if ctor._scrollBoundsDir == nil or ctor._scrollBoundsDir == "h" then
					if _g.Mouse.X < scalable_pos then
						local dist = scalable_pos - _g.Mouse.X

						ctor._scrollBoundsFrm = math.clamp(ctor._scrollBoundsFrm - ((400 + 5 * dist) / ctor._scrollBoundsRes) * step, 0, ctor.length - ctor.Zoom)
						LayerSystem.SetScrollFrame(ctor, ctor._scrollBoundsFrm + 0.5)
					elseif _g.Mouse.X > scalable_pos + scalable_size then
						local dist = _g.Mouse.X - (scalable_pos + scalable_size)

						ctor._scrollBoundsFrm = math.clamp(ctor._scrollBoundsFrm + ((400 + 5 * dist) / ctor._scrollBoundsRes) * step, 0, ctor.length - ctor.Zoom)
						LayerSystem.SetScrollFrame(ctor, ctor._scrollBoundsFrm + 0.5)
					end
				end
				
				if ctor._scrollBoundsDir == nil or ctor._scrollBoundsDir == "v" then
					if _g.Mouse.Y < timeline_pos then
						local dist = timeline_pos - _g.Mouse.Y
						ctor._scrollBoundsY = math.clamp(ctor._scrollBoundsY - (200 + 5 * dist) * step, 0, ctor._scrollBoundsYmax)
						ctor.LayerScroll:SetCanvasPosition(ctor._scrollBoundsY)
					elseif _g.Mouse.Y > timeline_pos + timeline_size then
						local dist = _g.Mouse.Y - (timeline_pos + timeline_size)
						ctor._scrollBoundsY = math.clamp(ctor._scrollBoundsY + (200 + 5 * dist) * step, 0, ctor._scrollBoundsYmax)
						ctor.LayerScroll:SetCanvasPosition(ctor._scrollBoundsY)
					end
				end
			end
			
			_g.GuiLib:AddInput(ctor.Timeline, {scroll = {
				func = function(dir)
					if _g.Input:AltHeld() then
						LayerSystem.SetSliderByFrames(ctor, -dir)
					elseif _g.Input:ShiftHeld() then
						ctor.LayerScroll:SetLineNumber(ctor.LayerScroll:GetLineNumber() + -dir)
					elseif _g.Input:ControlHeld() then
						ctor.NudgeTICallback(dir)
					else
						local Zoom_amount = -dir * (ctor.Zoom / 10)
						if Zoom_amount == 0 then Zoom_amount = -dir end 
						LayerSystem.SetZoomByFrames(ctor, Zoom_amount, false, {ToMouse = true})
					end
				end,
			}})

			ctor.LayerScroll.Canvas:GetPropertyChangedSignal("Position"):Connect(function()
				local tlPos = Vector2.new(ctor.Layers.CanvasPosition.X, ctor.LayerScroll:GetCanvasPosition())
				ctor.Layers.CanvasPosition = tlPos
				ctor.Scalable.SelectionBox.CanvasPosition = tlPos
			end)
			
			_g.GuiLib:AddInput(ctor.ZoomSlider.UI.Button, {down = {func = function() ctor.PlaybackHandler:Stop() end}})
		end

		do
			ctor.OpenSettings = UI.LayerList.TopDecor.OpenSettings
			ctor.open_frames = {}
			ctor.open_hover = {}
			
			local t = 2 * _g.Themer.QUICK_TWEEN
			
			for _, frame in pairs(ctor.OpenSettings:GetDescendants()) do
				if frame.Name == "Frame" then
					if frame.Parent.Name == "Hover" then
						ctor:AddPaintedItem(frame, {BackgroundColor3 = "text"})
						table.insert(ctor.open_hover, frame)
					else
						ctor:AddPaintedItem(frame, {BackgroundColor3 = "main"})
						table.insert(ctor.open_frames, frame)
					end
				end
			end
			_g.GuiLib:AddInput(ctor.OpenSettings, {hover = {caller_obj = ctor,
				func_start = function()
					for _, frame in pairs(ctor.open_hover) do
						_g.Themer:QuickTween(frame, t, {BackgroundTransparency = 0})
					end
					for _, frame in pairs(ctor.open_frames) do
						_g.Themer:QuickTween(frame, t, {BackgroundTransparency = 1})
					end
				end,
				func_ended = function()
					for _, frame in pairs(ctor.open_hover) do
						_g.Themer:QuickTween(frame, t, {BackgroundTransparency = 1})
					end
					for _, frame in pairs(ctor.open_frames) do
						_g.Themer:QuickTween(frame, t, {BackgroundTransparency = 0})
					end
				end,
			}})
			
			_g.GuiLib:AddInput(ctor.AddPose.Input, {down = {
				func = function() ctor.AddPoseCallback() end,
			}})
			
			_g.GuiLib:AddInput(ctor.Scalable.Poses.More, {down = {
				func = function() ctor.AddMoreCallback() end,
			}})
			
			ctor.LoopToggle = UI.LayerList.TopDecor.LoopToggle
			
			ctor:AddPaintedItem(ctor.LoopToggle.Bottom.Frame.UIStroke, {Color = "second"})
			ctor:AddPaintedItem(ctor.LoopToggle.Top.Frame.UIStroke, {Color = "second"})
			ctor:AddPaintedItem(ctor.LoopToggle.BottomCircle, {BackgroundColor3 = "second"})
			ctor:AddPaintedItem(ctor.LoopToggle.TopCircle, {BackgroundColor3 = "second"})
			
			ctor:AddPaintedItem(ctor.LoopToggle.Hover.Bottom.Frame.UIStroke, {Color = "text"})
			ctor:AddPaintedItem(ctor.LoopToggle.Hover.Top.Frame.UIStroke, {Color = "text"})
			ctor:AddPaintedItem(ctor.LoopToggle.Hover.BottomCircle, {BackgroundColor3 = "text"})
			ctor:AddPaintedItem(ctor.LoopToggle.Hover.TopCircle, {BackgroundColor3 = "text"})
			
			ctor:AddPaintedItem(ctor.LoopToggle.Off, {TextColor3 = "main"})
			ctor:AddPaintedItem(ctor.LoopToggle.OffHover, {TextColor3 = "text"})
			
			_g.GuiLib:AddInput(ctor.LoopToggle, {hover = {caller_obj = ctor,
				func_start = function()
					_g.Themer:QuickTween(ctor.LoopToggle.Bottom.Frame.UIStroke, t, {Transparency = 1})
					_g.Themer:QuickTween(ctor.LoopToggle.Top.Frame.UIStroke, t, {Transparency = 1})
					_g.Themer:QuickTween(ctor.LoopToggle.BottomCircle, t, {BackgroundTransparency = 1})
					_g.Themer:QuickTween(ctor.LoopToggle.TopCircle, t, {BackgroundTransparency = 1})
					
					_g.Themer:QuickTween(ctor.LoopToggle.Hover.Bottom.Frame.UIStroke, t, {Transparency = 0})
					_g.Themer:QuickTween(ctor.LoopToggle.Hover.Top.Frame.UIStroke, t, {Transparency = 0})
					_g.Themer:QuickTween(ctor.LoopToggle.Hover.BottomCircle, t, {BackgroundTransparency = 0})
					_g.Themer:QuickTween(ctor.LoopToggle.Hover.TopCircle, t, {BackgroundTransparency = 0})
					
					_g.Themer:QuickTween(ctor.LoopToggle.OffHover, t, {TextTransparency = 0})
					_g.Themer:QuickTween(ctor.LoopToggle.Off, t, {TextTransparency = 1})
				end,
				func_ended = function()
					_g.Themer:QuickTween(ctor.LoopToggle.Bottom.Frame.UIStroke, t, {Transparency = 0})
					_g.Themer:QuickTween(ctor.LoopToggle.Top.Frame.UIStroke, t, {Transparency = 0})
					_g.Themer:QuickTween(ctor.LoopToggle.BottomCircle, t, {BackgroundTransparency = 0})
					_g.Themer:QuickTween(ctor.LoopToggle.TopCircle, t, {BackgroundTransparency = 0})
					
					_g.Themer:QuickTween(ctor.LoopToggle.Hover.Bottom.Frame.UIStroke, t, {Transparency = 1})
					_g.Themer:QuickTween(ctor.LoopToggle.Hover.Top.Frame.UIStroke, t, {Transparency = 1})
					_g.Themer:QuickTween(ctor.LoopToggle.Hover.BottomCircle, t, {BackgroundTransparency = 1})
					_g.Themer:QuickTween(ctor.LoopToggle.Hover.TopCircle, t, {BackgroundTransparency = 1})
					
					_g.Themer:QuickTween(ctor.LoopToggle.OffHover, t, {TextTransparency = 1})
					_g.Themer:QuickTween(ctor.LoopToggle.Off, t, {TextTransparency = 0})
				end,
			}})
			

			ctor.AddItemButton = UI.LayerList.TopDecor.AddItem
			ctor:AddPaintedItem(ctor.AddItemButton.H1, {BackgroundColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.AddItemButton.H2, {BackgroundColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.AddItemButton.V, {BackgroundColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.AddItemButton.Hover.H1, {BackgroundColor3 = "text"})
			ctor:AddPaintedItem(ctor.AddItemButton.Hover.H2, {BackgroundColor3 = "text"})
			ctor:AddPaintedItem(ctor.AddItemButton.Hover.V, {BackgroundColor3 = "text"})
			_g.GuiLib:AddInput(ctor.AddItemButton, {hover = {caller_obj = ctor,
				func_start = function()
					_g.Themer:QuickTween(ctor.AddItemButton.Hover.H1, t, {BackgroundTransparency = 0})
					_g.Themer:QuickTween(ctor.AddItemButton.Hover.H2, t, {BackgroundTransparency = 0})
					_g.Themer:QuickTween(ctor.AddItemButton.Hover.V, t, {BackgroundTransparency = 0})
					_g.Themer:QuickTween(ctor.AddItemButton.H1, t, {BackgroundTransparency = 1})
					_g.Themer:QuickTween(ctor.AddItemButton.H2, t, {BackgroundTransparency = 1})
					_g.Themer:QuickTween(ctor.AddItemButton.V, t, {BackgroundTransparency = 1})
				end,
				func_ended = function()
					_g.Themer:QuickTween(ctor.AddItemButton.Hover.H1, t, {BackgroundTransparency = 1})
					_g.Themer:QuickTween(ctor.AddItemButton.Hover.H2, t, {BackgroundTransparency = 1})
					_g.Themer:QuickTween(ctor.AddItemButton.Hover.V, t, {BackgroundTransparency = 1})
					_g.Themer:QuickTween(ctor.AddItemButton.H1, t, {BackgroundTransparency = 0})
					_g.Themer:QuickTween(ctor.AddItemButton.H2, t, {BackgroundTransparency = 0})
					_g.Themer:QuickTween(ctor.AddItemButton.V, t, {BackgroundTransparency = 0})
				end,
			}})

			ctor:AddPaintedItem(ctor.ScrollBar.Bar, {BackgroundColor3 = "third"})
			ctor:AddPaintedItem(ctor.ScrollBar.Bar.Start.Frame, {BackgroundColor3 = "second"})
			ctor:AddPaintedItem(ctor.ScrollBar.Bar.End.Frame, {BackgroundColor3 = "second"})
			ctor:AddPaintedItem(ctor.ScrollBar.Past.Frame, {BackgroundColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.ScrollBar.Future.Frame, {BackgroundColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.ScrollBar.Time.ActLine, {BackgroundColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.MoveLine, {BackgroundColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.Scalable.Line.ActLine, {BackgroundColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.Scalable.Line.Drag, {BackgroundColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.AddPose.Frame, {BackgroundColor3 = "third"})
			ctor:AddPaintedItem(ctor.AddPose.Frame.UIStroke, {Color = "third"})
			ctor:AddPaintedItem(ctor.LayerList.TopDecor.Resize.Frame, {BackgroundColor3 = "second"})
			ctor:AddPaintedItem(ctor.LayerList.TopDecor.CurrentTime.Frame, {BackgroundColor3 = "main"})
			ctor:AddPaintedItem(ctor.LayerList.TopDecor.CurrentTime.FrameDisplay.Label, {TextColor3 = "main"})
			ctor:AddPaintedItem(ctor.LayerList.TopDecor.CurrentTime.Time.Label, {TextColor3 = "main"})
			ctor:AddPaintedItem(ctor.LayerList.TopDecor.Stats.Frame, {BackgroundColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.LayerList.TopDecor.Stats.FPS.Label, {TextColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.LayerList.TopDecor.Stats.KeyframeCount.Label, {TextColor3 = "highlight"})
			ctor:AddPaintedItem(ctor.Scalable.Poses.More.Frame, {BackgroundColor3 = "main"})
			ctor:AddPaintedItem(ctor.Scalable.Poses.More.Frame.UIStroke, {Color = "main"})
		end
		
		LayerSystem.Reset(ctor)
	end

	return ctor
end

function LayerSystem:update_kf_count(count)
	self.LayerList.TopDecor.Stats.KeyframeCount.Label.Text = tostring(count).." KEYFRAME"..(count == 1 and "" or "S")
end

do
	function LayerSystem:Reset()
		self.PlaybackHandler:Stop()
		self.SelectionHandler:DeselectAll()
		
		if self.CurrentFile and self.RigOnlyMode then
			self.CurrentFile:Destroy()
		end
		
		self.RigOnlyMode = false
		self.CameraReferencePart = nil
		self.CurrentFile = nil
		self.FileCreated = nil
		self.UI.Visible = false
		self.NoFile.Visible = true
		
		_g.time_offset = 0

		self:SetFPS(_g.DEFAULT_FPS)
		self:SetSliderFrame(0)
		self.PlaybackHandler:SetLoop(false)

		self.PlaybackHandler.ActiveTracks = {}
		self.PlaybackHandler.InvalidKeyframeTracks = {}

		local ItemObjects = {}

		for _, Container in pairs(self.LayerHandler.LayerContainer.Objects) do
			table.insert(ItemObjects, Container.ItemObject)
		end

		for _, ItemObject in pairs(ItemObjects) do
			self.LayerHandler:RemoveItemObject(ItemObject)
		end
		
		self.KeyframeCount = 0
		self:update_kf_count(self.KeyframeCount)

		self:SetScrollFrame(0)
		self:SetTimelineLength(_g.DEFAULT_FRAMES)
		self:SetZoomPercentage(0)
		
		self.PlaybackHandler:SetPlayArea(0, _g.DEFAULT_FRAMES)

		self.LayerScroll:SetLineNumber(1)
	end
	
	function LayerSystem:TurnOffRigOnlyMode()
		self.RigOnlyMode = false
		self:SaveFile()
		self.CurrentFile.Parent = nil
	end

	function LayerSystem:SaveFile()
		assert(self.CurrentFile, "No file open.")

		if self.RigOnlyMode then
			self.export_hook()
		else
			local file = Instance.new("StringValue")
			file.Name = self.CurrentFile.Name

			local Data = {}

			local RefPath = self.CameraReferencePart and Path:new(self.CameraReferencePart) or nil
			Data.Information = {
				Length = self.length,
				Looped = self.PlaybackHandler.Loop,
				ExportPriority = self.ExportPriority,
				Modified = os.time(),
				Created = self.FileCreated,
				CamRef = RefPath and RefPath:Serialize() or nil,
				FPS = self.FPS ~= 60 and self.FPS or nil,
			}
			if RefPath then
				RefPath:Destroy()
			end

			Data.Items = {}

			local ItemObjects = self.LayerHandler.LayerContainer

			for ind = ItemObjects.size, 1, -1 do
				local ItemObject = ItemObjects.Objects[ind].ItemObject
				local data, folder = ItemObject:Serialize()

				table.insert(Data.Items, data)
				folder.Name = ItemObjects.size - ind + 1
				folder.Parent = file
			end

			file.Value = game:GetService("HttpService"):JSONEncode(Data)

			file.Parent = self.CurrentFile.Parent

			self.CurrentFile:Destroy()
			self.CurrentFile = file
		end
	end

	function LayerSystem:OpenFile(File)
		if self.CurrentFile then
			self:Reset()
		end

		local tryOpen = _g.Files.OpenFile(File)
		if tryOpen == nil then return false end

		self.CurrentFile = File
		
		local Info = tryOpen.Information
		if Info.Length then
			self:SetTimelineLength(Info.Length)
			self:SetZoomPercentage(0)
		end
		if Info.Looped then
			self.PlaybackHandler:SetLoop(Info.Looped)
		end
		if Info.ExportPriority then
			self.ExportPriority = Info.ExportPriority
		else
			self.ExportPriority = "Action"
		end
		self.FileCreated = Info.Created
		if Info.CamRef then
			local RefPath = Path.Deserialize(Info.CamRef)
			if RefPath then
				self.CameraReferencePart = RefPath:GetItem()
				RefPath:Destroy()
			end
		end
		if Info.FPS then
			self:SetFPS(Info.FPS)
		end
		
		self.PlaybackHandler:SetPlayArea(0, self.length)
		
		local Items = tryOpen.Items
		local item_collapse = {}
		local collapse = {}

		for ind, ItemTbl in pairs(Items) do
			local itemObjFolder = File:FindFirstChild(tostring(ind))
			if itemObjFolder then
				local ItemObj, err, track_tbl = ItemObject.Deserialize(self, ItemTbl, itemObjFolder)
				if ItemObj then
					self.LayerHandler:AddItemObject(ItemObj)
					table.insert(item_collapse, ItemObj)
					table.insert(collapse, track_tbl)
				end
			end
		end
		if self.LayerHandler.LayerContainer.size > 0 then
			self.LayerHandler:SetActiveItemObject(self.LayerHandler.LayerContainer.Objects[1].ItemObject)
			
			for _, tbl in pairs(collapse) do
				table.sort(tbl, function(a,b) return a.hierLevel > b.hierLevel end)
				for _, lsi in pairs(tbl) do
					lsi:Collapse(true)
				end
			end
			for ind, item in pairs(item_collapse) do
				if ind ~= #item_collapse then
					item.ObjectLabel:Collapse(true)
				end
			end
		end

		self.UI.Visible = true
		self.NoFile.Visible = false

		return true
	end
end

do
	local timeline_size; local line_count
	local pixels_per_frame; local pixels_per_line
	local cont_offset
	local columns

	function LayerSystem:SetupTickFrameCoords(ini_frm, offset)
		timeline_size = self.Scalable.AbsoluteSize; line_count = self.LayerScroll:GetCanvasLines()
		pixels_per_frame = timeline_size.X / self.length; pixels_per_line = timeline_size.Y / line_count
		
		columns = {}
		if self.LayerHandler.ActiveItemObject and next(self.LayerHandler.ActiveItemObject.PoseMap) then
			local has_zero
			local has_slider
			local has_length
			for pos, _ in pairs(self.LayerHandler.ActiveItemObject.PoseMap) do
				if pos == 0 then has_zero = true end 
				if pos == self.SliderFrame then has_slider = true end
				if pos == self.length then has_length = true end 
				table.insert(columns, pos)
			end
			
			if not has_slider then
				table.insert(columns, self.SliderFrame)
			end
			table.sort(columns, function(a,b) return a < b end)
			if not has_zero then
				table.insert(columns, 1, 0)
			end
			if not has_length then
				table.insert(columns, self.length)
			end
		end
		if #columns == 0 then
			columns = {0, self.SliderFrame, self.length}
		end
		
		if ini_frm then
			cont_offset = 0
			local _, _, cont = self:GetFrameAtMousePosition(offset)
			cont_offset = cont - ini_frm
		else
			cont_offset = 0
		end
	end

	function LayerSystem:GetFrameAtXPositionOnTimeline(x_pos)
		if timeline_size.X == 0 then
			return 0, 0, 0
		end
		local continuous = x_pos / pixels_per_frame - cont_offset
		local   discrete = math.floor(continuous + 0.5)
		local      final = math.clamp(discrete, 0, self.length)

		return final, discrete, continuous
	end
	function LayerSystem:GetFrameAtXPosition(x_pos)
		return self:GetFrameAtXPositionOnTimeline(x_pos - self.Scalable.AbsolutePosition.X)
	end
	function LayerSystem:GetFrameAtMousePosition(offset)
		if _g.Input:ControlHeld() then
			local f, d, c = self:GetFrameAtXPosition(_g.Mouse.X + offset)
			return _g.ClosestValue(columns, f, 1), d, c
		else
			return self:GetFrameAtXPosition(_g.Mouse.X + offset)
		end
	end

	function LayerSystem:GetLineAtYPositionOnList(y_pos)
		if timeline_size.Y == 0 then
			return 1, 0, 0, 0
		end
		local continuous = y_pos / pixels_per_line + 1
		local   discrete = math.floor(continuous)
		local      final = math.clamp(discrete, 1, line_count)

		local per
		if continuous < 1 then
			per = 0
		elseif continuous > line_count then
			per = 1
		else
			per = continuous - discrete
		end
		return final, per, discrete, continuous
	end
	function LayerSystem:GetLineAtYPosition(y_pos)
		return self:GetLineAtYPositionOnList(y_pos - self.Scalable.AbsolutePosition.Y)
	end
	function LayerSystem:GetLineAtMousePosition(offset)
		return self:GetLineAtYPosition(_g.Mouse.Y + offset)
	end
end

do
	function LayerSystem:ConnectScrollBounds(value, dir)
		if value and self.sb_event == nil then
			local sb_res = self.Scalable.AbsoluteSize.X / self.length
			local sb_frame = self.ScrollFrame
			local sb_y = self.LayerScroll:GetCanvasPosition()
			local sb_ymax = self.LayerScroll:GetMaxCanvasPosition()

			local scalable_pos = self.Scalable.Parent.AbsolutePosition.X
			local scalable_size = self.Scalable.Parent.AbsoluteSize.X

			local timeline_pos = self.Scalable.Parent.AbsolutePosition.Y + 26
			local timeline_size = self.Scalable.Parent.AbsoluteSize.Y - 26

			self.sb_event = _g.run_serv.RenderStepped:Connect(function(step)
				if dir == nil or dir == "h" then
					if _g.Mouse.X < scalable_pos then
						local dist = scalable_pos - _g.Mouse.X

						sb_frame = math.clamp(sb_frame - ((400 + 5 * dist) / sb_res) * step, 0, self.length - self.Zoom)
						self:SetScrollFrame(sb_frame)
					elseif _g.Mouse.X > scalable_pos + scalable_size then
						local dist = _g.Mouse.X - (scalable_pos + scalable_size)

						sb_frame = math.clamp(sb_frame + ((400 + 5 * dist) / sb_res) * step, 0, self.length - self.Zoom)
						self:SetScrollFrame(sb_frame)
					end
				end

				if dir == nil or dir == "v" then
					if _g.Mouse.Y < timeline_pos then
						local dist = timeline_pos - _g.Mouse.Y
						sb_y = math.clamp(sb_y - (200 + 5 * dist) * step, 0, sb_ymax)
						self.LayerScroll:SetCanvasPosition(sb_y)
					elseif _g.Mouse.Y > timeline_pos + timeline_size then
						local dist = _g.Mouse.Y - (timeline_pos + timeline_size)
						sb_y = math.clamp(sb_y + (200 + 5 * dist) * step, 0, sb_ymax)
						self.LayerScroll:SetCanvasPosition(sb_y)
					end
				end
			end)
		elseif not value and self.sb_event then
			self.sb_event:Disconnect()
			self.sb_event = nil
		end
	end

	function LayerSystem:MoveTickActive(value, frm, offset)
		if value then
			self:UpdateMoveTick(frm, offset)
		end
		
		self.Scalable.TickFrame.Visible = not value
		self.Scalable.Line.Drag.Tick.Visible = not value
		self.MoveTick.Visible = value
		
		if not value then
			local frame_text, time_text = _g.FormatFrameTime(self.SliderFrame + _g.time_offset, self.FPS)
			self.LayerList.TopDecor.CurrentTime.FrameDisplay.Label.Text = frame_text
			self.LayerList.TopDecor.CurrentTime.Time.Label.Text = time_text
			
			self.OffsetTick.Visible = false
		elseif offset and offset > 0 then
			self.OffsetTick.Visible = value
		end
	end

	function LayerSystem:UpdateMoveTick(frm, offset)
		local frame_text, time_text = _g.FormatFrameTime(frm + _g.time_offset, self.FPS)
		self.LayerList.TopDecor.CurrentTime.FrameDisplay.Label.Text = frame_text
		self.LayerList.TopDecor.CurrentTime.Time.Label.Text = time_text
		
		self.MoveTick.Text = tostring(frm)
		self.MoveTick.Position = UDim2.new(frm / self.length, 0, 0, self.TimeTickTemplate.Position.Y.Offset)

		if offset and offset > 0 then
			frm = frm + offset
			self.OffsetTick.Text = tostring(frm)
			self.OffsetTick.Position = UDim2.new(frm / self.length, 0, 0, self.TimeTickTemplate.Position.Y.Offset)
		end
	end
end

do
	local presetScales = {5, 10, 15, 30, 60, 120, 300, 600, 900, 1800, 3600, 7200, 18000, 36000, 54000, 108000}
	local numScales = #presetScales

	local function FindScale(frames)
		if frames == 30 then return 2 end
		frames = math.floor(frames / 8)
		
		if frames <= presetScales[1] then return presetScales[1] end
		if frames >= presetScales[numScales] then return presetScales[numScales] end

		return _g.ClosestValue(presetScales, frames, 8)
	end

	function LayerSystem:_UpdateTimeTicks()
		local newScale = FindScale(self.Zoom)
		local newStart = math.clamp(_g.round(self.ScrollFrame - math.floor(self.Zoom / 10), newScale), 0, self.length)
		local newEnd = math.clamp(_g.round(self.ScrollFrame + self.Zoom + math.floor(self.Zoom / 10), newScale), 0, self.length)

		local TickFrame = self.Scalable.TickFrame
		local GuideFrame = self.Scalable.Guides

		local NewTimeUI = {}

		for ind = newStart, newEnd, newScale do
			if TickFrame:FindFirstChild("Tick"..ind) then
				table.insert(NewTimeUI, {TickFrame["Tick"..ind], GuideFrame["Guide"..ind]})

				TickFrame["Tick"..ind].Position = UDim2.new(ind / self.length, 0, 0, self.TimeTickTemplate.Position.Y.Offset)
				TickFrame["Tick"..ind].Parent = nil

				GuideFrame["Guide"..ind].Position = UDim2.new(ind / self.length, 0, 0, 0)
				GuideFrame["Guide"..ind].Parent = nil
			else
				local NewTick = self.TimeTickTemplate:Clone()
				NewTick.Name = "Tick"..ind
				NewTick.Text = ind
				NewTick.Position = UDim2.new(ind / self.length, 0, 0, self.TimeTickTemplate.Position.Y.Offset)
				self:AddPaintedItem(NewTick, {TextColor3 = "main"})

				local NewGuide = self.TimeGuideTemplate:Clone()
				NewGuide.Name = "Guide"..ind
				NewGuide.Position = UDim2.new(ind / self.length, 0, 0, 0)
				self:AddPaintedItem(NewGuide, {BackgroundColor3 = "highlight"})

				table.insert(NewTimeUI, {NewTick, NewGuide})
			end
		end

		for _, t in pairs(TickFrame:GetChildren()) do
			self:RemovePaintedItem(t)
			t:Destroy()
		end
		for _, g in pairs(GuideFrame:GetChildren()) do
			self:RemovePaintedItem(g)
			g:Destroy()
		end

		for _, tbl in pairs(NewTimeUI) do
			tbl[1].Parent = TickFrame
			tbl[2].Parent = GuideFrame
		end
	end
end

do
	function LayerSystem:SetTimelineLength(frames)
		local old_length = self.length

		local last = self.LayerHandler:GetLastKeyframePosition()
		if last < _g.MIN_FRAMES then
			last = _g.MIN_FRAMES
		end
		self.length = math.clamp(frames, last, _g.MAX_FRAMES)
		
		if self.PlaybackHandler.PlayArea_Start > self.length then
			self.PlaybackHandler:SetPlayArea(0, self.length)
		elseif self.PlaybackHandler.PlayArea_End == old_length or self.PlaybackHandler.PlayArea_End > self.length then
			self.PlaybackHandler:SetPlayArea(self.PlaybackHandler.PlayArea_Start, self.length)
		else
			self.PlaybackHandler:SetPlayArea(self.PlaybackHandler.PlayArea_Start, self.PlaybackHandler.PlayArea_End)
		end

		for i = 1, #self.LayerHandler.LayerSystemItems, 1 do
			local LayerSystemItem = self.LayerHandler.LayerSystemItems[i]
			if _g.objIsType(LayerSystemItem, "Track") then
				LayerSystemItem.TrackItems:Iterate(function(TrackItem)
					TrackItem:_Position()
					TrackItem:_Size()
				end)
			end
		end

		self:SetZoomFrames(self.Zoom)
		self:SetSliderFrame(self.SliderFrame)
		self.LayerHandler:refresh_poseframe(self.LayerHandler.ActiveItemObject)
	end

	function LayerSystem:SetFPS(fps)
		self.FPS = fps
		_g.current_fps = fps
		
		self.LayerList.TopDecor.Stats.FPS.Label.Text = tostring(fps).." FPS"

		self:SetZoomFrames(self.Zoom)
		self:SetSliderFrame(self.SliderFrame)
	end
	
	do
		local move_slider

		local ini_canvas_pos
		local ini_scroll_pos
		local ini_slider_pos
		local frames_per_pixel

		function LayerSystem:_PanBegin(SelectBoxArea, ini_pos)
			move_slider = _g.Input:ShiftHeld() and SelectBoxArea == self.Timeline

			if not move_slider then
				ini_canvas_pos = self.LayerScroll:GetCanvasPosition()
				frames_per_pixel = self.length / self.Scalable.AbsoluteSize.X
				ini_scroll_pos = self.ScrollFrame
			else
				ini_slider_pos = self.SliderFrame
				self:SetupTickFrameCoords()
				self:SetSliderFrame(self:GetFrameAtMousePosition(0))
				self:ConnectScrollBounds(true, "h")
			end
		end

		function LayerSystem:_PanChanged(SelectBoxArea, changed)
			if not move_slider then
				if SelectBoxArea == self.Timeline then
					self:SetScrollFrame(ini_scroll_pos - (changed.X * frames_per_pixel))
				end
				self.LayerScroll:SetCanvasPosition(ini_canvas_pos - changed.Y)
			else
				self:SetSliderFrame(self:GetFrameAtMousePosition(0))
			end
		end

		function LayerSystem:_PanEnd(SelectBoxArea)
			if move_slider then
				self:ConnectScrollBounds(false)
			end
		end
	end

	do
		function LayerSystem:SetZoomFrames(frames, inputted, data)
			local timeline_ini_size = self.Scalable.Parent.AbsoluteSize.X
			local timeline_pos = self.Scalable.Parent.AbsolutePosition.X

			local anchor_pos
			local anchor_frm

			if data and data.ToMouse then
				anchor_pos = _g.Mouse.X
				self:SetupTickFrameCoords()
				anchor_frm = self:GetFrameAtMousePosition(0)
			elseif data and data.AnchorRight then
				anchor_pos = self.ScrollFrame + self.Zoom
			else
				anchor_pos = self.Scalable.Line.AbsolutePosition.X
				anchor_frm = self.SliderFrame
			end

			self.Zoom = math.clamp(frames, (_g.MIN_FRAMES / 2), self.length)
			local timeline_scale = self.length / self.Zoom
			self.Scalable.Size = UDim2.new(self.length / self.Zoom, 0, 1, 0)
			self.ScrollBar.Bar.Size = UDim2.new(self.Zoom / self.length, 1, 1, 0)

			if not inputted then
				self.ZoomSlider:Set((self.length - self.Zoom) / (self.length - (_g.MIN_FRAMES / 2)))
			end

			if data and data.AnchorLeft then
				self:SetScrollFrame(self.ScrollFrame)
			elseif data and data.AnchorRight then
				self:SetScrollFrame(anchor_pos - self.Zoom)
			else
				local scalable_size = timeline_ini_size * timeline_scale
				local pos_at_zero = (scalable_size / self.length) * anchor_frm + timeline_pos
				self:SetScrollFrame((pos_at_zero - anchor_pos) * (self.length / scalable_size))
			end

			self:_UpdateTimeTicks()
		end
		function LayerSystem:SetZoomByFrames(frameDifference, inputted, data)
			self:SetZoomFrames(self.Zoom + frameDifference, inputted, data)
		end
		function LayerSystem:SetZoomPercentage(percent, inputted, data)
			self:SetZoomFrames(self.length - ((self.length - (_g.MIN_FRAMES / 2)) * percent), inputted, data)
		end
	end

	do
		function LayerSystem:SetScrollFrame(frame, inputted)
			self.ScrollFrame = math.clamp(frame, 0, self.length - self.Zoom)
			self.Scalable.Position = self.Scalable.Position + UDim2.new(-self.Scalable.Position.X.Scale + (-self.ScrollFrame / self.Zoom), 0, 0, 0)

			if not inputted then
				local scrollbar_pos = self.length - self.Zoom ~= 0 and (1 - self.ScrollBar.Bar.Size.X.Scale) * (self.ScrollFrame / (self.length - self.Zoom)) or 0
				self.ScrollBar.Bar.Position = UDim2.new(scrollbar_pos, 0, 0, 0)
			end

			self:_UpdateTimeTicks()
		end
		function LayerSystem:SetScrollByFrames(delta, inputted)
			self:SetScrollFrame(self.ScrollFrame + delta, inputted)
		end
		function LayerSystem:SetScrollPercentage(percent, inputted)
			self:SetScrollFrame((self.length - self.Zoom) * percent, inputted)
		end

		local frames_per_pixel
		local ini_scroll_frame

		function LayerSystem:_ScrollDragBegin(Bar, ini_pos)
			frames_per_pixel = self.length / self.ScrollBar.AbsoluteSize.X
			ini_scroll_frame = self.ScrollFrame
		end
		function LayerSystem:_ScrollDragChanged(Bar, changed)
			local add_frames = frames_per_pixel * changed.X
			self:SetScrollFrame(ini_scroll_frame + add_frames)
		end

		local ini_Zoom
		local bounds = {}

		function LayerSystem:_MinimapZoomBegin(but, ini_pos)
			frames_per_pixel = self.length / self.ScrollBar.AbsoluteSize.X
			ini_Zoom = self.Zoom
			bounds = {-self.ScrollFrame, self.length - (self.ScrollFrame + self.Zoom)}
		end

		function LayerSystem:_ZoomLeftChanged(but, changed)
			local add_frames = math.clamp(frames_per_pixel * changed.X, bounds[1], math.huge)
			self:SetZoomFrames(ini_Zoom - add_frames, false, {AnchorRight = true})
		end

		function LayerSystem:_ZoomRightChanged(but, changed)
			local add_frames = math.clamp(frames_per_pixel * changed.X, -math.huge, bounds[2])
			self:SetZoomFrames(ini_Zoom + add_frames, false, {AnchorLeft = true})
		end
	end

	do
		function LayerSystem:refresh_on_pose()
			if self.LayerHandler.ActiveItemObject and not self.PlaybackHandler.Playing then
				local pos = self.LayerHandler.ActiveItemObject.PoseMap[self.SliderFrame]
				if pos and not self.is_on_pose then
					self.is_on_pose = true
					self:SetItemPaint(self.AddPose.Frame, {BackgroundColor3 = "main"}, _g.Themer.QUICK_TWEEN)
					self:SetItemPaint(self.AddPose.Frame.UIStroke, {Color = "main"}, _g.Themer.QUICK_TWEEN)
				elseif not pos and self.is_on_pose then
					self.is_on_pose = false
					self:SetItemPaint(self.AddPose.Frame, {BackgroundColor3 = "third"}, _g.Themer.QUICK_TWEEN)
					self:SetItemPaint(self.AddPose.Frame.UIStroke, {Color = "third"}, _g.Themer.QUICK_TWEEN)
				end
			elseif self.is_on_pose then
				self.is_on_pose = false
				self:SetItemPaint(self.AddPose.Frame, {BackgroundColor3 = "third"}, _g.Themer.QUICK_TWEEN)
				self:SetItemPaint(self.AddPose.Frame.UIStroke, {Color = "third"}, _g.Themer.QUICK_TWEEN)
			end
			self.AddPose.Input.Visible = not self.is_on_pose
		end
		
		function LayerSystem:SetSliderFrame(frame)
			local ini_frame = self.SliderFrame

			self.SliderFrame = math.clamp(math.floor(frame), 0, self.length)
			local per = self.SliderFrame / self.length

			self.Scalable.Line.Position = UDim2.new(per, 0, 0, 0)
			self.ScrollBar.Time.Position = UDim2.new(per, 0, 0, 0)

			local str_frm = tostring(self.SliderFrame)
			self.Scalable.Line.Drag.Tick.Text = str_frm
			local new_x_size = (#str_frm * 7) + 6
			if self.Scalable.Line.Drag.Size.X.Offset ~= new_x_size then
				self.Scalable.Line.Drag.Size = UDim2.new(0, new_x_size, 0, 12)
			end
			
			local frame_text, time_text = _g.FormatFrameTime(self.SliderFrame + _g.time_offset, self.FPS)
			self.LayerList.TopDecor.CurrentTime.FrameDisplay.Label.Text = frame_text
			self.LayerList.TopDecor.CurrentTime.Time.Label.Text = time_text
			
			self:refresh_on_pose()
			self.PlaybackHandler:UpdateTracks()
		end
		function LayerSystem:SetSliderByFrames(delta)
			self:SetSliderFrame(self.SliderFrame + delta)
		end
		function LayerSystem:SetSliderPercentage(percent)
			self:SetSliderFrame(self.length * percent + 0.5)
		end
		
		local ini_drag_pos
		local ini_slider_pos

		function LayerSystem:_SliderDragBegin(Slider, ini_pos)
			self.PlaybackHandler:Stop()
			ini_drag_pos = Slider.AbsolutePosition.X + (Slider.Size.X.Offset / 2) - ini_pos.X
			ini_slider_pos = self.SliderFrame
			self:SetupTickFrameCoords(ini_slider_pos, ini_drag_pos)
			self:ConnectScrollBounds(true, "h")
		end
		function LayerSystem:_SliderDragChanged(Slider, changed)
			self:SetSliderFrame(self:GetFrameAtMousePosition(ini_drag_pos))
		end
		function LayerSystem:_SliderDragEnded(Slider)
			self:SetSliderFrame(self.SliderFrame)
			self:ConnectScrollBounds(false)
		end

		function LayerSystem:_TickFrameDragBegin(TickFrame, ini_pos)
			self.PlaybackHandler:Stop()
			self:SetupTickFrameCoords()
			self:_TickFrameDragChanged(TickFrame, nil)
			self:SetSliderFrame(self:GetFrameAtXPosition(ini_pos.X))
			ini_slider_pos = self.SliderFrame
			self:ConnectScrollBounds(true, "h")
		end
		function LayerSystem:_TickFrameDragChanged(TickFrame, changed)
			self:SetSliderFrame(self:GetFrameAtMousePosition(0))
		end
	end

	do
		local iniSize
		local abs_x

		function LayerSystem:_ResizeDragBegin(but, ini_pos)
			iniSize = self.LayerList.Size.X.Offset
			abs_x = self.UI.AbsoluteSize.X
		end
		function LayerSystem:_ResizeDragChanged(but, changed)
			local newSize = math.clamp(iniSize + changed.X, 200, abs_x)

			self.LayerList.Size = self.LayerList.Size + UDim2.new(0, -self.LayerList.Size.X.Offset + newSize, 0, 0)
			self.Timeline.Size = self.Timeline.Size + UDim2.new(0, -self.Timeline.Size.X.Offset - newSize, 0, 0)

			self.Timeline.Position = self.Timeline.Position + UDim2.new(0, -self.Timeline.Position.X.Offset + newSize, 0, 0)
		end
	end
end

return LayerSystem
]]></ProtectedString>
							<int64 name="SourceAssetId">-1</int64>
							<BinaryString name="Tags"></BinaryString>
						</Properties>
					</Item>
					<Item class="ModuleScript" referent="RBX04509C56E310400BBDF190B60C8E3561">
						<Properties>
							<BinaryString name="AttributesSerialize"></BinaryString>
							<SecurityCapabilities name="Capabilities">0</SecurityCapabilities>
							<bool name="DefinesCapabilities">false</bool>
							<Content name="LinkedSource"><null></null></Content>
							<string name="Name">ItemObject</string>
							<string name="ScriptGuid">{50DC9230-BE83-471C-80F5-F9F4D9E24EBD}</string>
							<ProtectedString name="Source"><![CDATA[local _g = _G.MoonGlobal; _g.req("Object", "Marker", "Keyframe", "Path", "LSIContainer", "ObjectLabel", "KeyframeTrack", "MarkerTrack", "DiscreteKeyframeTrack", "RigKeyframeTrack", "MotorTrack", "BoneTrack", "Divider")
local ItemObject = super:new()

function ItemObject:new(LayerSystem, Item)
	local ctor = super:new(LayerSystem)
	table.insert(ctor.type, 1, script.Name)
	setmetatable(ctor, self)
	self.__index = self

	if LayerSystem then
		ctor.LayerSystem = LayerSystem
		ctor.Path = Path:new(Item)
		ctor.Errored = false
		ctor.item_prop_list = _g.ItemTable.Items[ctor.Path.ItemType]
		ctor.PoseMap = {}
		ctor.active = false
		
		if Item.ClassName == "Model" then
			ctor.model_ref_pos = Item.PrimaryPart.CFrame
			ctor.model_color = {}
			ctor.model_transparency = {}
			ctor.model_reflectance = {}
			ctor.model_size = {}
			ctor.bone_size = {}
			ctor.joint_size = {}
			ctor.mesh_size = {}
			for _, obj in pairs(Item:GetDescendants()) do
				if obj:IsA("BasePart") then
					table.insert(ctor.model_color, {obj, obj.Color})
					table.insert(ctor.model_transparency, obj)
					table.insert(ctor.model_reflectance, {obj, obj.Reflectance, 1 - obj.Reflectance})
					table.insert(ctor.model_size, {obj, obj.Size, ctor.model_ref_pos:ToObjectSpace(obj.CFrame)})
				elseif obj.ClassName == "Decal" then
					table.insert(ctor.model_transparency, obj)	
				elseif obj.ClassName == "Bone" then
					table.insert(ctor.bone_size, {obj, obj.CFrame})
				elseif obj:IsA("JointInstance") then
					table.insert(ctor.joint_size, {obj, obj.C0, obj.C1})
				elseif obj:IsA("SpecialMesh") and obj.MeshType == Enum.MeshType.FileMesh then
					table.insert(ctor.mesh_size, {obj, obj.Scale, obj.Offset})
				end
			end
		end

		ctor.MainContainer = LSIContainer:new(ctor.Path.ItemType.."_"..ctor.Path.Item.Name)
		ctor.EnabledTracks = 0
		ctor.ObjectLabel = nil
		ctor.MarkerTrack = nil

		ctor.PropertyContainer = nil
		ctor.PropertyMap = {}
		ctor.PropertyDivider = nil

		ctor.RigContainer = nil
		ctor.RigMap = {}
		ctor.RigDivider = nil
		ctor.OnionSkin = nil

		ctor.MainContainer.ItemObject = ctor
		ctor.ObjectLabel = ObjectLabel:new(LayerSystem, ctor)
		ctor.MainContainer:Add(ctor.ObjectLabel)
		
		_g.GuiLib:AddInput(ctor.ObjectLabel.ListComponent, {down = {func = function() 
			if ctor.LayerSystem.LayerHandler.ActiveItemObject == ctor then
				game.Selection:Set({ctor.Path:GetItem()})
			else
				ctor.LayerSystem.LayerHandler:SetActiveItemObject(ctor)
			end
		end}})
		_g.GuiLib:AddInput(ctor.ObjectLabel.ListComponent.AllTracksEnable, {click = {func = function() 
			ctor.LayerSystem.LayerHandler:SetActiveItemObject(ctor) 
			ItemObject.ToggleTracks(ctor) 
		end}})
	end

	return ctor
end

local SpecTracks = {}; for _, spec in pairs(_g.spec_c:GetChildren()) do SpecTracks[spec.Name] = require(spec) end
local ActionTracks = {}; for _, act in pairs(_g.act_c:GetChildren()) do ActionTracks[act.Name] = require(act) end

function ItemObject.ItemFactory(LayerSystem, Item, PropList, MarkerTrack)
	assert(LayerSystem ~= nil, "LayerSystem is nil.")

	local NewObject = ItemObject:new(LayerSystem, Item)

	for _, prop in pairs(PropList) do
		if prop == "Rig" then
			NewObject:AddRig()
		else
			NewObject:AddProperty(prop)
		end
	end
	if MarkerTrack then
		NewObject:AddEventTrack()
	end

	return NewObject
end

function ItemObject.Deserialize(LayerSystem, itemObjData, itemObjFolder)
	local GetPath, err = Path.Deserialize(itemObjData.Path)
	if not GetPath then return false, err end
	
	local props = {}
	for _, data_folder in pairs(itemObjFolder:GetChildren()) do
		if data_folder.ClassName == "Folder" and data_folder.Name ~= "MarkerTrack" then
			table.insert(props, data_folder.Name)
		end
	end

	local ItemObj = ItemObject.ItemFactory(LayerSystem, GetPath.Item, props, itemObjFolder:FindFirstChild("MarkerTrack") ~= nil)
	local collapse = {}

	for _, data_folder in pairs(itemObjFolder:GetChildren()) do
		if data_folder.ClassName == "Folder" then
			if data_folder.Name == "Rig" and ItemObj.RigContainer then
				if data_folder:FindFirstChild("_joint") then
					for _, joint_folder in pairs(data_folder:GetChildren()) do
						if joint_folder:FindFirstChild("_hier") and ItemObj.RigMap[joint_folder._hier.Value] then
							local kf_track = ItemObj.RigMap[joint_folder._hier.Value]
							for _, kf_folder in pairs(joint_folder._keyframes:GetChildren()) do
								local kf, err = Keyframe.Deserialize(kf_folder)
								if kf then
									kf_track:AddKeyframe(kf, true)
								end
							end
							if joint_folder:FindFirstChild("_collapsed") then
								table.insert(collapse, kf_track)
							end
							if joint_folder:FindFirstChild("_highlight") then
								kf_track:SetHandleHidden(true)
							end
							if joint_folder:FindFirstChild("default") then
								kf_track.defaultValue = _g.ItemTable.GetValue(joint_folder.default)
							end
						end
					end
				else
					for _, jointFolder in pairs(data_folder:GetChildren()) do
						if jointFolder.ClassName == "Folder" then
							if ItemObj.RigMap[jointFolder.Name] then
								for _, kfFolder in pairs(jointFolder:GetChildren()) do
									local getKf, err = Keyframe.Deserialize(kfFolder)
									if getKf then
										ItemObj.RigMap[jointFolder.Name]:AddKeyframe(getKf, true)
									end
								end
								if jointFolder:FindFirstChild("_collapsed") then
									table.insert(collapse, ItemObj.RigMap[jointFolder.Name])
								end
								if jointFolder:FindFirstChild("_highlight") then
									ItemObj.RigMap[jointFolder.Name]:SetHandleHidden(true)
								end
							end
						end
					end
				end
			elseif data_folder.Name == "MarkerTrack" then
				for _, markerFolder in pairs(data_folder:GetChildren()) do
					if markerFolder.ClassName == "Folder" then

						local getMarker, err = Marker.Deserialize(markerFolder)
						if getMarker then
							ItemObj.MarkerTrack:AddMarker(getMarker, true)
						end

					end
				end
			elseif ItemObj.PropertyMap[data_folder.Name] then
				if data_folder:FindFirstChild("default") then
					ItemObj.PropertyMap[data_folder.Name].defaultValue = _g.ItemTable.GetValue(data_folder.default)
				end
				for _, kfFolder in pairs(data_folder:GetChildren()) do
					if data_folder.ClassName == "Folder" then

						local getKf, err = Keyframe.Deserialize(kfFolder)
						if getKf then
							ItemObj.PropertyMap[data_folder.Name]:AddKeyframe(getKf, true)
						end

					end
				end
			end
		end
	end
	
	if itemObjFolder:FindFirstChild("_RigContainer_collapsed") then
		table.insert(collapse, ItemObj.RigDivider)
	end
	if itemObjFolder:FindFirstChild("_PropertyContainer_collapsed") then
		table.insert(collapse, ItemObj.PropertyDivider)
	end

	LayerSystem.PlaybackHandler:BufferKeyframeTracks()
	
	return ItemObj, nil, collapse
end

function ItemObject:add_pose(frm_pos)
	local tbl = self.PoseMap[frm_pos]
	if tbl == nil then
		self.PoseMap[frm_pos] = {0, ui = nil}; tbl = self.PoseMap[frm_pos]
		tbl.frm_pos = frm_pos
		if self.active then
			self.LayerSystem.LayerHandler:add_pose(tbl)
		end
	end
	tbl[1] = tbl[1] + 1
end

function ItemObject:remove_pose(frm_pos)
	local tbl = self.PoseMap[frm_pos]
	tbl[1] = tbl[1] - 1
	if tbl[1] == 0 then
		self.PoseMap[frm_pos] = nil
		if tbl.ui then
			self.LayerSystem.LayerHandler:remove_pose(tbl)
		end
	end
end

function ItemObject:Destroy()
	if self.LayerSystem.LayerHandler.LayerContainer:Contains(self.MainContainer) then
		assert(false, "ItemObject is in a LayerHandler.")
	end
	
	if self.OnionSkin then
		self:ClearOnionSkin()
	end

	if self.RigContainer then
		self:RemoveRig()
	end

	self.MainContainer:Iterate(function(LayerSystemItem)
		if not _g.objIsType(LayerSystemItem, "ObjectLabel") then
			LayerSystemItem:Destroy()
		end
	end)
	self.ObjectLabel:Destroy()
	self.MainContainer:Destroy()
	super.Destroy(self)
end

function ItemObject:Serialize()
	local itemObjData = {}
	local itemObjFolder = Instance.new("Folder")

	if self.RigContainer and self.RigContainer.Objects[1].collapsed then
		local colVal = Instance.new("IntValue", itemObjFolder)
		colVal.Name = "_RigContainer_collapsed"
	end
	if self.PropertyContainer and self.PropertyContainer.Objects[1].collapsed then
		local colVal = Instance.new("IntValue", itemObjFolder)
		colVal.Name = "_PropertyContainer_collapsed"
	end

	itemObjData.Path = self.Path:Serialize()

	for prop, KeyframeTrack	in pairs(self.PropertyMap) do
		local kfTrack = Instance.new("Folder", itemObjFolder)
		kfTrack.Name = prop
		if KeyframeTrack.defaultValue ~= nil then
			_g.ItemTable.StoreValue("default", KeyframeTrack.defaultValue, kfTrack)
		end
