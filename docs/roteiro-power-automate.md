# Roteiro do fluxo no Power Automate (Premium)

Entrada dos apontamentos do app **Eu Vi um Empreendimento** na Sabesp: recebe o JSON, salva as fotos, registra na Lista (banco do painel) e dispara o e-mail ao gestor Alexandre Marques. Montagem estimada: 1 a 2 horas.

## Parte A: preparar o SharePoint (15 min)

Em um site SharePoint da sua área (ex.: o site da equipe), crie:

### 1. Biblioteca de documentos `FotosEmpreendimentos`
Sem colunas extras. O fluxo cria uma pasta por protocolo (ex.: `EMP-2026-123456/`) com as fotos dentro.

### 2. Lista `Empreendimentos`
Colunas (nome interno sem acento; o nome de exibição pode ter):

| Coluna | Tipo | Observação |
|---|---|---|
| Title | Texto | recebe o protocolo (EMP-2026-123456) |
| Status | Escolha | `Novo`, `Em análise`, `Virada concluída`, `Improcedente` (padrão: Novo) |
| Tipo | Escolha | Prédio residencial, Casas / condomínio, Comercial, Misto / outro |
| Estagio | Escolha | Terreno / fundação, Estrutura subindo, Acabamento, Pronta ou habitada |
| Porte | Escolha | até 10, 11 a 50, 51 a 200, mais de 200, não sei |
| HidrometroVisivel | Sim/Não | |
| HidrometroNumero | Texto | |
| Observacao | Texto múltiplas linhas | |
| Local | Texto | endereço por extenso |
| Municipio | Texto | |
| UN | Texto | "Leste" ou "A CONFIRMAR" |
| Latitude | Número (6 decimais) | posição do pino |
| Longitude | Número (6 decimais) | |
| DistPinoGpsM | Número | distância pino × GPS, auditoria |
| LocalFonte | Texto | `gps` ou `pino` |
| Nome | Texto | quem apontou |
| Telefone | Texto | |
| Unidade | Texto | sigla (GACE etc.) |
| RegistradoEm | Texto | data/hora que o app mostrou |
| Fotos | Hiperlink | link da pasta na biblioteca |
| PossivelDuplicata | Sim/Não | marcado pelo fluxo |
| DuplicataDe | Texto | protocolo do registro próximo, se houver |
| PDE | Texto | preenchido depois, na investigação interna |

As colunas Status e PDE são o coração do painel: o gestor trabalha nelas.

## Parte B: o fluxo (passo a passo)

Crie um fluxo **Automatizado > Quando uma solicitação HTTP é recebida** (conector Premium, que você tem).

### Passo 1: gatilho "When an HTTP request is received"
- Método: `POST`.
- Em "Esquema JSON do corpo da solicitação", cole:

```json
{
  "type": "object",
  "properties": {
    "app": { "type": "string" },
    "versao": { "type": "string" },
    "protocolo": { "type": "string" },
    "tipo": { "type": "string" },
    "estagio": { "type": "string" },
    "porte": { "type": "string" },
    "hidrometroVisivel": { "type": "boolean" },
    "hidrometroNumero": { "type": "string" },
    "observacao": { "type": "string" },
    "local": { "type": "string" },
    "municipio": { "type": "string" },
    "un": { "type": "string" },
    "unFonte": { "type": "string" },
    "gestor": { "type": "string" },
    "lat": { "type": "number" },
    "lon": { "type": "number" },
    "gpsLat": { "type": ["number", "null"] },
    "gpsLon": { "type": ["number", "null"] },
    "distPinoGpsM": { "type": ["number", "null"] },
    "localFonte": { "type": "string" },
    "nome": { "type": "string" },
    "telefone": { "type": "string" },
    "unidade": { "type": "string" },
    "registradoEm": { "type": "string" },
    "fotos": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "nome": { "type": "string" },
          "rotulo": { "type": "string" },
          "conteudo": { "type": "string" }
        }
      }
    }
  },
  "required": ["protocolo", "tipo", "lat", "lon", "nome"]
}
```

### Passo 2: validação simples (Condição)
`app` **é igual a** `eu-vi-um-empreendimento`. No ramo "Não": ação **Response** com status `403` e encerrar. Barreira mínima, já que a URL do gatilho fica exposta no HTML público do app.

### Passo 3: salvar as fotos (Apply to each sobre `fotos`)
Dentro do loop, ação **SharePoint > Criar arquivo**:
- Endereço do site: o seu site.
- Caminho da pasta: `/FotosEmpreendimentos/@{triggerBody()?['protocolo']}` (o SharePoint cria a pasta sozinho).
- Nome do arquivo: `@{items('Apply_to_each')?['nome']}`
- Conteúdo do arquivo: `base64ToBinary(items('Apply_to_each')?['conteudo'])` (expressão, não texto).

Importante: é o `base64ToBinary` que evita foto corrompida. Nunca passe o base64 cru como conteúdo.

### Passo 4: checar duplicata (raio de ~150 m)
Ação **SharePoint > Obter itens** na lista `Empreendimentos` com "Filter Query":

```
Latitude ge @{sub(triggerBody()?['lat'], 0.0014)} and Latitude le @{add(triggerBody()?['lat'], 0.0014)} and Longitude ge @{sub(triggerBody()?['lon'], 0.0015)} and Longitude le @{add(triggerBody()?['lon'], 0.0015)}
```

0.0014 grau de latitude é cerca de 155 m; é um quadrado, aproximação suficiente. Depois, **Compor** duas variáveis:
- `ehDuplicata` = `greater(length(outputs('Obter_itens')?['body/value']), 0)`
- `duplicataDe` = `if(greater(length(outputs('Obter_itens')?['body/value']), 0), first(outputs('Obter_itens')?['body/value'])?['Title'], '')`

Não bloqueie o registro: um segundo apontamento da mesma obra meses depois é informação boa (a obra evoluiu de estágio).

### Passo 5: criar o item na Lista
Ação **SharePoint > Criar item** em `Empreendimentos`, mapeando campo a campo do gatilho. Além deles:
- Status: `Novo`
- Fotos: URL da pasta, ex.: `https://SEUSITE.sharepoint.com/sites/SUAAREA/FotosEmpreendimentos/@{triggerBody()?['protocolo']}`
- PossivelDuplicata / DuplicataDe: saídas do passo 4.

### Passo 6: e-mail ao gestor
Ação **Outlook > Enviar um email (V2)**:
- Para: e-mail do Alexandre Marques (fica aqui no fluxo; trocar destinatário nunca mexe no app).
- Assunto: `[Empreendimento] @{triggerBody()?['protocolo']} · @{triggerBody()?['tipo']} · @{triggerBody()?['municipio']}`
- Corpo (HTML), com os dados principais e dois links:
  - Mapa: `https://maps.google.com/?q=@{triggerBody()?['lat']},@{triggerBody()?['lon']}`
  - Item da lista (link do item criado no passo 5).
  - Se `ehDuplicata`: uma linha de alerta "Já existe apontamento a menos de 150 m: @{outputs('duplicataDe')}".
- Anexos: antes do e-mail, adicione uma ação **Selecionar (Select)** para converter as fotos ao formato de anexo:
  - De (From): `@{triggerBody()?['fotos']}`
  - Mapear: chave `Name` com valor `@{item()?['nome']}` e chave `ContentBytes` com valor `@{item()?['conteudo']}`
  
  No campo Anexos do e-mail, alterne para o modo matriz (ícone de alternância à direita) e informe `@{body('Selecionar')}`. O Outlook aceita ContentBytes em base64 direto do app; as fotos de 1280 px têm 200 a 400 KB cada, bem abaixo do limite.

### Passo 7: Response
Ação **Response** com status `200` e corpo `{ "ok": true, "protocolo": "@{triggerBody()?['protocolo']}" }`. Sem isso o app considera falha e pede novo envio.

## Parte C: ligar o app (5 min)
1. Salve o fluxo e copie a "URL do HTTP POST" do gatilho.
2. No `index.html`, troque `const FLUXO_URL='';` pela URL copiada.
3. Commit e push: o Pages atualiza em um minuto e o modo rascunho desliga sozinho (o aviso amarelo do recibo some).

## Parte D: teste ponta a ponta
1. Antes de mexer no app, teste o fluxo com o botão "Testar" do Power Automate colando um JSON de exemplo (há um pronto no console do navegador: o modo rascunho imprime o pacote exato a cada envio).
2. Confira: pasta criada com fotos abríveis, item na lista, e-mail com anexos no celular e no Outlook.
3. Ligue o `FLUXO_URL` e faça um apontamento real na rua.

## Armadilhas conhecidas (da comunidade Power Automate)
- Foto corrompida no anexo: sempre `base64ToBinary` no Criar arquivo; no e-mail, ContentBytes recebe o base64 puro. Não misturar.
- Imagem embutida no corpo do e-mail some em alguns clientes: use anexo + link da pasta, nunca `<img>` com base64.
- "Obter itens" filtra no máximo 5000: sem problema por anos; se a lista crescer muito, indexar as colunas Latitude e Longitude.
- A URL do gatilho contém a assinatura de acesso. Quem tiver a URL consegue postar. A validação do passo 2 filtra ruído; se a diretoria pedir mais, a evolução é colocar uma API Management na frente ou mover o envio para um proxy. Para uso interno, o padrão do Eu vi um Vazamento tem se mostrado suficiente.

## Depois do fluxo no ar
1. Painel fase 1: duas exibições na própria Lista (por Status e por Município), com as colunas Status, Tipo, Estagio, Porte, Municipio, Nome. O Alexandre trabalha direto nela, trocando o Status e preenchendo o PDE.
2. Painel fase 2: Power BI sobre a Lista com mapa de pontos e o funil Novo → Em análise → Virada concluída. Esse funil mede o resultado do produto: economias viradas.
