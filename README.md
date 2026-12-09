-- LocalScript: coloque em StarterPlayer > StarterPlayerScripts

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local NOME_PASTA = "EventoNatal"

-- cada tipo ganha sua propria linha no painel
local TIPOS = {
	{ nome = "PresenteDourado", rotulo = "Presente Gold", cor = Color3.fromRGB(255, 200, 0), ativo = false },
	{ nome = "PresentesNoel", rotulo = "Presente Normal", cor = Color3.fromRGB(255, 70, 70), ativo = false },
}

local marcadores = {} -- [objeto] = { tipo, linha, texto, destaque }
local conexoes = {} -- desligadas quando o painel e fechado

local function conectar(sinal, funcao)
	table.insert(conexoes, sinal:Connect(funcao))
end

---------------------------------------------------------------- MENU
local gui = Instance.new("ScreenGui")
gui.Name = "MenuNatal"
gui.ResetOnSpawn = false
gui.IgnoreGuiInset = true -- alinha as linhas com a camera
gui.Parent = playerGui

local LARGURA, ALTURA_TOPO, ALTURA_LINHA = 180, 28, 38
local ALTURA = ALTURA_TOPO + #TIPOS * ALTURA_LINHA + 8

local function novo(classe, props, pai)
	local obj = Instance.new(classe)
	for chave, valor in pairs(props) do
		obj[chave] = valor
	end
	obj.Parent = pai
	return obj
end

local function arredondar(obj, raio)
	novo("UICorner", { CornerRadius = UDim.new(0, raio) }, obj)
end

local function novoTexto(texto, tamanho, posicao, fonte, letra, cor, pai)
	return novo("TextLabel", {
		Text = texto, Size = tamanho, Position = posicao, Font = fonte, TextSize = letra,
		TextColor3 = cor, BackgroundTransparency = 1, ZIndex = 12,
		TextXAlignment = Enum.TextXAlignment.Left,
	}, pai)
end

local menu = novo("Frame", {
	Size = UDim2.fromOffset(LARGURA, ALTURA),
	Position = UDim2.fromOffset(20, 150),
	BackgroundColor3 = Color3.fromRGB(20, 22, 28),
	BorderSizePixel = 0, Active = true, ClipsDescendants = true, ZIndex = 10,
}, gui)
arredondar(menu, 8)
novo("UIStroke", { Color = Color3.fromRGB(55, 60, 75), Thickness = 1 }, menu)

local topo = novo("Frame", {
	Size = UDim2.new(1, 0, 0, ALTURA_TOPO),
	BackgroundColor3 = Color3.fromRGB(30, 33, 42),
	BorderSizePixel = 0, Active = true, ZIndex = 11,
}, menu)
arredondar(topo, 8)

novoTexto("EVENTO DE NATAL", UDim2.new(1, -60, 1, 0), UDim2.fromOffset(10, 0),
	Enum.Font.GothamBold, 11, Color3.fromRGB(235, 237, 245), topo)

local function botaoTopo(texto, x)
	local botao = novo("TextButton", {
		Text = texto, Size = UDim2.fromOffset(22, 20), Position = UDim2.new(1, x, 0, 4),
		BackgroundColor3 = Color3.fromRGB(48, 52, 65), BorderSizePixel = 0,
		TextColor3 = Color3.new(1, 1, 1), Font = Enum.Font.GothamBold, TextSize = 12, ZIndex = 13,
	}, topo)
	arredondar(botao, 5)
	return botao
end

local botaoMinimizar = botaoTopo("-", -52)
local botaoFechar = botaoTopo("X", -26)
botaoFechar.BackgroundColor3 = Color3.fromRGB(170, 55, 60)

for i, tipo in ipairs(TIPOS) do
	local y = ALTURA_TOPO + 4 + (i - 1) * ALTURA_LINHA

	local opcao = novo("TextButton", {
		Text = "", Size = UDim2.new(1, 0, 0, ALTURA_LINHA), Position = UDim2.fromOffset(0, y),
		BackgroundTransparency = 1, ZIndex = 11,
	}, menu)

	local caixa = novo("Frame", {
		Size = UDim2.fromOffset(16, 16), Position = UDim2.fromOffset(10, 8),
		BackgroundColor3 = Color3.fromRGB(35, 38, 48), BorderSizePixel = 0, ZIndex = 12,
	}, opcao)
	arredondar(caixa, 4)
	novo("UIStroke", { Color = tipo.cor, Thickness = 1.5 }, caixa)

	local marca = novoTexto("✓", UDim2.fromScale(1, 1), UDim2.fromOffset(0, 0),
		Enum.Font.GothamBold, 13, Color3.fromRGB(20, 22, 28), caixa)
	marca.TextXAlignment = Enum.TextXAlignment.Center
	marca.Visible = false

	novoTexto(tipo.rotulo, UDim2.new(1, -40, 0, 16), UDim2.fromOffset(34, 8),
		Enum.Font.GothamMedium, 12, Color3.fromRGB(235, 237, 245), opcao)
	tipo.relogio = novoTexto("Spawn: aguardando", UDim2.new(1, -40, 0, 12), UDim2.fromOffset(34, 24),
		Enum.Font.Gotham, 10, Color3.fromRGB(145, 150, 170), opcao)

	conectar(opcao.Activated, function()
		tipo.ativo = not tipo.ativo
		marca.Visible = tipo.ativo
		caixa.BackgroundColor3 = tipo.ativo and tipo.cor or Color3.fromRGB(35, 38, 48)
	end)
end

local minimizado = false
conectar(botaoMinimizar.Activated, function()
	minimizado = not minimizado
	botaoMinimizar.Text = minimizado and "+" or "-"
	menu.Size = UDim2.fromOffset(LARGURA, minimizado and ALTURA_TOPO or ALTURA)
end)

-- arrastar o painel pela barra de cima (mouse e toque)
local arrastando, inicioToque, inicioMenu = false, nil, nil

conectar(topo.InputBegan, function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		arrastando, inicioToque, inicioMenu = true, input.Position, menu.Position
	end
end)

conectar(UserInputService.InputChanged, function(input)
	if arrastando and (input.UserInputType == Enum.UserInputType.MouseMovement
		or input.UserInputType == Enum.UserInputType.Touch) then
		local d = input.Position - inicioToque
		menu.Position = UDim2.fromOffset(inicioMenu.X.Offset + d.X, inicioMenu.Y.Offset + d.Y)
	end
end)

conectar(UserInputService.InputEnded, function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
		arrastando = false
	end
end)

---------------------------------------------------------------- ESP
-- retorna uma parte VISIVEL do presente (nil se sumiu)
local function parteVisivel(obj)
	if obj:IsA("BasePart") and obj.Transparency < 0.95 then
		return obj
	end
	for _, d in ipairs(obj:GetDescendants()) do
		if d:IsA("BasePart") and d.Transparency < 0.95 then
			return d
		end
	end
	return nil
end

-- pasta (ou model com varios models dentro) = cada filho e um presente
local function ehGrupo(obj)
	return obj:IsA("Folder") or (obj:IsA("Model") and obj:FindFirstChildOfClass("Model") ~= nil)
end

local function buscarPresentes()
	local lista = {} -- [objeto] = tipo
	local pasta = workspace:FindFirstChild(NOME_PASTA)
	if not pasta then return lista end

	for _, obj in ipairs(pasta:GetDescendants()) do
		for _, tipo in ipairs(TIPOS) do
			if obj.Name == tipo.nome then
				if ehGrupo(obj) then
					for _, filho in ipairs(obj:GetChildren()) do
						lista[filho] = tipo
					end
				else
					lista[obj] = tipo
				end
			end
		end
	end
	return lista
end

local function criarMarcador(obj, tipo)
	local linha = Instance.new("Frame")
	linha.AnchorPoint = Vector2.new(0.5, 0.5)
	linha.BackgroundColor3 = tipo.cor
	linha.BorderSizePixel = 0
	linha.Visible = false
	linha.Parent = gui

	local texto = Instance.new("TextLabel")
	texto.AnchorPoint = Vector2.new(0.5, 1)
	texto.Size = UDim2.fromOffset(120, 20)
	texto.BackgroundTransparency = 1
	texto.TextColor3 = tipo.cor
	texto.TextStrokeTransparency = 0
	texto.Font = Enum.Font.GothamBold
	texto.TextSize = 13
	texto.Visible = false
	texto.Parent = gui

	local destaque = Instance.new("Highlight")
	destaque.FillColor = tipo.cor
	destaque.FillTransparency = 0.5
	destaque.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
	destaque.Adornee = obj
	destaque.Parent = gui

	marcadores[obj] = { tipo = tipo, linha = linha, texto = texto, destaque = destaque }
end

local function removerMarcador(obj)
	local m = marcadores[obj]
	if not m then return end
	m.linha:Destroy()
	m.texto:Destroy()
	m.destaque:Destroy()
	marcadores[obj] = nil
end

---------------------------------------------------------------- TEMPO DE SPAWN
-- o intervalo e MEDIDO: tempo entre os dois ultimos spawns vistos
local ESPERA_INICIAL = 5 -- ignora o que carrega logo que voce entra
local MESMA_LEVA = 3 -- presentes que surgem juntos contam como um spawn
local inicio = os.clock()
local conhecidos = {} -- [objeto] = true (visiveis na ultima checagem)

local function registrarSpawn(tipo, agora)
	if tipo.ultimo and agora - tipo.ultimo <= MESMA_LEVA then return end
	if tipo.ultimo then
		tipo.intervalo = agora - tipo.ultimo
	end
	tipo.ultimo = agora
end

local function formatar(segundos)
	segundos = math.max(0, math.ceil(segundos))
	return string.format("%02d:%02d", segundos // 60, segundos % 60)
end

local function atualizarRelogios(agora)
	for _, tipo in ipairs(TIPOS) do
		if not tipo.ultimo then
			tipo.relogio.Text = "Spawn: aguardando"
		elseif not tipo.intervalo then
			tipo.relogio.Text = "Medindo... " .. formatar(agora - tipo.ultimo)
		else
			local falta = tipo.ultimo + tipo.intervalo - agora
			tipo.relogio.Text = falta > 0 and ("Spawn em ~" .. formatar(falta)) or "Spawn a qualquer momento"
		end
	end
end

-- adiciona os novos, remove os que sumiram e registra os spawns
local function sincronizar()
	local agora = os.clock()
	local atuais = buscarPresentes()
	local visiveis = {}

	for obj, tipo in pairs(atuais) do
		if parteVisivel(obj) then
			visiveis[obj] = true
			if not conhecidos[obj] and agora - inicio > ESPERA_INICIAL then
				registrarSpawn(tipo, agora)
			end
		end
	end
	conhecidos = visiveis

	for obj, m in pairs(marcadores) do
		if not visiveis[obj] or not m.tipo.ativo then
			removerMarcador(obj)
		end
	end

	for obj, tipo in pairs(atuais) do
		if tipo.ativo and visiveis[obj] and not marcadores[obj] then
			criarMarcador(obj, tipo)
		end
	end

	atualizarRelogios(agora)
end

---------------------------------------------------------------- TEMPO REAL
local ultimaChecagem = 0

conectar(RunService.RenderStepped, function()
	if os.clock() - ultimaChecagem >= 0.1 then
		ultimaChecagem = os.clock()
		sincronizar()
	end

	local camera = workspace.CurrentCamera
	local tela = camera.ViewportSize
	local origem = Vector2.new(tela.X / 2, tela.Y) -- parte de baixo da tela

	for obj, m in pairs(marcadores) do
		local parte = parteVisivel(obj)
		if not parte or not obj:IsDescendantOf(workspace) then
			removerMarcador(obj) -- sumiu: some na hora
		else
			local ponto = camera:WorldToViewportPoint(parte.Position)
			local naFrente = ponto.Z > 0

			m.linha.Visible = naFrente
			m.texto.Visible = naFrente

			if naFrente then
				local destino = Vector2.new(ponto.X, ponto.Y)
				local delta = destino - origem
				local meio = (origem + destino) / 2

				m.linha.Position = UDim2.fromOffset(meio.X, meio.Y)
				m.linha.Size = UDim2.fromOffset(delta.Magnitude, 2)
				m.linha.Rotation = math.deg(math.atan2(delta.Y, delta.X))

				local distancia = (camera.CFrame.Position - parte.Position).Magnitude
				m.texto.Position = UDim2.fromOffset(destino.X, destino.Y - 8)
				m.texto.Text = string.format("%s [%d]", m.tipo.rotulo, math.floor(distancia))
			end
		end
	end
end)

conectar(botaoFechar.Activated, function()
	for _, conexao in ipairs(conexoes) do
		conexao:Disconnect()
	end
	gui:Destroy() -- remove o painel, as linhas e os destaques
end)
