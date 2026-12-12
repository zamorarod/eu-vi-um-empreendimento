# Eu Vi um Empreendimento: versão 0.5

App interno Sabesp: o empregado aponta uma obra em construção (foto + GPS) para mapear a virada do cadastro comercial de "industrial" (em obras) para "residencial".

PWA de arquivo único (`index.html`), mesma base comprovada do **Eu vi um Vazamento** (Leaflet, carimbo nas fotos, geocodificação Nominatim/BigDataCloud, GPS com diagnóstico), hospedagem no GitHub Pages.

## Fluxo de telas
1. **Fotos**: Frente da obra em até 3 ângulos (1 obrigatória, 2ª incentivada) · Placa da construtora (opcional) · Hidrômetro (opcional). Carimbo com data/hora/GPS.
2. **Investigação rápida**, tudo em toques: tipo de obra, estágio, porte estimado, hidrômetro visível (+ nº se legível), observação curta.
3. **Onde e quem viu**: mapa com pino ajustável, endereço, UN detectada; nome/telefone/unidade lembrados no aparelho.
4. **Recibo**: protocolo `EMP-AAAA-NNNNNN` + resumo.

## Detecção da Unidade de Negócio
- `UN_POLY` (polígonos): para onde a UN corta municípios (RMSP). **Carregado com o polígono da UN Leste (base do app Vazamento).**
- `MUN_UN` (município → UN): restante do estado. **Semente com os municípios da UN Leste. Ampliar quando houver base oficial.**
- Município fora da base → registro segue com `un: "A CONFIRMAR"`, sem travar o envio.
- Sem internet/Leaflet, o app segue funcionando só com o GPS.

## Contrato de dados (POST JSON → Power Automate)
`FLUXO_URL` em `index.html` (ligado ao fluxo "Eu Vi um Empreendimento - Entrada"; vazio = modo rascunho).

```json
{
  "app": "eu-vi-um-empreendimento", "versao": "0.5",
  "protocolo": "EMP-2026-123456",
  "tipo": "Prédio residencial",
  "estagio": "Estrutura subindo",
  "porte": "11 a 50",
  "hidrometroVisivel": true,
  "hidrometroNumero": "A23B456789",
  "observacao": "texto livre curto",
  "local": "Rua X, Bairro, Município",
  "municipio": "Suzano",
  "un": "Leste", "unFonte": "município | polígono",
  "lat": -23.55, "lon": -46.63,
  "gpsLat": -23.55, "gpsLon": -46.63, "distPinoGpsM": 12,
  "localFonte": "gps | pino",
  "nome": "…", "telefone": "…", "unidade": "GACE",
  "registradoEm": "12/12/2026 15:25",
  "fotos": [ { "nome": "EMP-2026-123456-1.jpg", "rotulo": "Frente da obra", "conteudo": "<base64>" } ]
}
```

## Fluxo Power Automate (a construir)
1. Trigger HTTP (schema acima) → validação.
2. Para cada foto: `base64ToBinary(conteudo)` → salvar na **biblioteca** `Empreendimentos/<protocolo>/` (nunca embutir base64 no corpo do e-mail).
3. Criar item na **Lista SharePoint** (banco do painel): protocolo, tipo, estágio, porte, hidrômetro, município, UN, lat/lon, status `Novo`, autor, links das fotos.
4. **Deduplicação**: buscar itens num raio de ~150 m; se existir, registrar como novo avistamento do mesmo empreendimento em vez de duplicar.
5. Tabelas no fluxo: `município → UN` e `UN → gestor/e-mail` (atualizáveis sem tocar no app).
6. E-mail ao gestor com fotos anexas + link do item. Por ora tudo concentrado no gestor Alexandre Marques; a tabela UN → gestor fica pronta para a descentralização futura.
7. Painel: visões da Lista (fase 1) → Power BI com mapa e funil Novo → Virada (fase 2).

## Entregas
- [x] Rascunho do app (telas, captura, carimbo, UN, protocolo, modo rascunho)
- [x] Base inicial: polígono e municípios da UN Leste (do app Vazamento); destino único Alexandre Marques
- [x] Repositório GitHub + Pages + ícones: https://zamorarod.github.io/eu-vi-um-empreendimento/
- [x] Fluxo Power Automate + Lista SharePoint, com validação de entrada (roteiro: docs/roteiro-power-automate.md)
- [x] `FLUXO_URL` ligado e testado ponta a ponta
- [ ] Painel (visões da Lista → Power BI)
- [ ] Offline (service worker do vistorias-campo), fase 2
