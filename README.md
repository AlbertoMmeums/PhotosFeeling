# Edição Fotográfica Supervisionada — aplicativo web instalável

Aplicativo independente (PWA) criado a partir do espaço Edição Fotográfica Supervisionada.

## O que ele faz

1. **Enviar** — você inclui a fotografia.
2. **Avaliar** — medições de luz, cor, nitidez, histograma e paleta no próprio aparelho.
3. **Supervisionar** — marcação de distrações com viabilidade de remoção, risco e recomendação (remover / atenuar / manter), prompts propostos com motivos e catálogo completo dos 170 prompts do guia + especial Hora Dourada Dramática.
4. **Aplicar** — só depois da sua aprovação: intensidade, ajustes finos, saída Original/4K/8K, antes/depois, calibração “um pouco menos / mais um pouco”, download JPG/PNG e galeria da sessão.

## Diferença para o espaço no Muse

Neste aplicativo independente, a análise e a edição rodam **no próprio aparelho** — a foto não sai do dispositivo. A remoção de distrações usa preenchimento local do entorno e os prompts viram receitas de luz/cor/nitidez. O texto integral de cada prompt continua disponível para copiar e usar num editor de IA.

Para edição generativa completa (remoção inteligente, reconstrução de fundo), o próximo passo é ligar o aplicativo a um serviço de IA com chave própria — isso envolve custo por foto editada.

## Como instalar

O aplicativo precisa estar hospedado num endereço HTTPS para o navegador oferecer a instalação:

- **Android (Chrome):** abra o endereço do aplicativo → menu ⋮ → **Instalar aplicativo** (ou “Adicionar à tela inicial”).
- **Windows (Chrome/Edge):** abra o endereço → ícone de instalação na barra de endereço → **Instalar**.
- **iPhone (Safari):** abra o endereço → Compartilhar → **Adicionar à Tela de Início**.

Depois de instalado, ele abre como aplicativo, com ícone próprio, e funciona sem internet para o fluxo local.

## Arquivos

- `index.html` — o aplicativo (página única, catálogo embutido)
- `manifest.webmanifest` — manifesto de instalação
- `sw.js` — funcionamento offline
- `icons/` — ícones 192×192 e 512×512
- `catalogo.json` — catálogo dos 171 presets extraído do guia

## Hospedagem

Basta publicar esta pasta em qualquer hospedagem de sites estáticos com HTTPS (por exemplo, GitHub Pages, Netlify ou Vercel). Não há servidor nem banco de dados: tudo roda no aparelho do usuário.
