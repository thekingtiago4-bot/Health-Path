# Health Path — instruções para o Claude

App À PARTE (não é o Health Log nem o Health Search): **KM de ida e volta e valor do frete** das rotas de agregados
que saem da base de Araraquara. Dono e único usuário: Tiago. Site: https://thekingtiago4-bot.github.io/Health-Path/
JS puro, sem framework e sem build. Antes ficava em `thekingtiago4-bot/Health-Log/path/` (até a 2.0.0).

## Arquivos
- `index.html`, `path.css`, `path.js` = o app. `Health-Path.html` = o MESMO app num arquivo só, gerado por
  `node montar.js` — regerar SEMPRE que mudar `index.html`/`path.css`/`path.js`.
- `manifest.webmanifest`, `sw.js` (só para instalar; sempre rede, sem cache), `icons/`, `fonts/` (Barlow), `data/municipios.json` (sedes IBGE).
- Testes: `NODE_PATH=$(npm root -g) node testes/path.js` (Playwright; serviços de rota e mapa simulados; planilha FICTÍCIA montada na hora por `testes/xlsx-ficticio.js`).

## Como funciona (2.0.x)
- Base fixa Araraquara/SP (código IBGE 3503208), linha cinza que não sai; de fábrica base + 4 linhas de cidade (mínimo 5; + Linha / − Linha, máx. 11 cidades). Linhas vazias são ignoradas.
- Sempre ida e volta: ida = base → … → última cidade; volta = última → base (rota própria). Ordem arrumada sozinha (2.1.0, pedido do Tiago: "a sequência vem embaralhada"): a última cidade da ida é SEMPRE a MAIS LONGE da base, e o caminho até ela é o mais curto passando por todas (conta exata, `melhorGiro`), pela distância de estrada (`table` do OSRM, uma consulta; se falhar, linha reta). Assim vai das mais perto até a mais longe, cidade a cidade.
- KM e tempo "como o Google Maps": rota mais rápida, média Valhalla (valhalla1.openstreetmap.de) + OSRM (routing.openstreetmap.de). Pedágio: só avisa sim/não (`has_toll` do Valhalla), sem valor.
- Motorista ou placa: autocompletar (começo da placa ou pedaço do nome; ↑ ↓ Enter). Cadastro = planilha de agregados carregada NO APARELHO ("Carregar planilha", leitor .xlsx próprio) → localStorage `hp:cad`.
- Frete = KM total × faixa do motorista; "-" na planilha = sem faixa (só KM). Enter calcula; o formulário zera sozinho; lista "Rotas calculadas" em sessionStorage `hp:lista`.
- Mapa (2.2.0): **Leaflet 1.9.4** (`vendor/`, sem CDN; no `Health-Path.html` vai embutido por `montar.js`) com fundo Esri cinza sem nomes (claro/escuro), ida cheia, volta tracejada laranja, cidades numeradas (B = base), escala e botões + −; roda do mouse NÃO dá zoom (a página rola).
- Dentro de iframe (Ctrl+D do Health Search): `html.embutido`; Esc/Ctrl+D mandam `{hp:'fechar'}` ao pai; recebe `{hp:'foco'}`.

## Regras do Tiago
- **A FAIXA DE CÁLCULO (R$ por km) É SEGREDO.** Nunca na tela, em dica, no texto copiado, na lista, em console, no `window.HP`, no Git. A planilha (nomes, placas, faixas) NUNCA vai para o repositório (ele é público). O teste confere.
- Português do Brasil, linguagem de galpão. Mesma identidade dos outros apps (cores `--aqua/--sup/--linha…`, Barlow, tema escuro padrão).
- Botão criado é botão clicado: rodar os testes antes de publicar. Não inventar KM, tempo, valor nem coordenadas.
- Para fora só saem coordenadas das sedes (IBGE) e pedidos do mapa de fundo. Nunca nome, placa ou valor.
- Versão `D.D.D` (`VERSAO` em path.js + rodapé do index + cache do sw.js). Publicar: versão, `node montar.js`, testes, commit e push em `main`.
- Terminar dizendo o que foi testado e o que não deu para testar.
