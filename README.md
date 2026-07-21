# Roteiro Foz do Iguaçu

Web app de página única com o roteiro da viagem a Foz do Iguaçu, agosto de 2026. Feito para abrir no celular durante a viagem, sem zoom e com toque grande. Funciona offline depois da primeira visita.

## Como usar

- **Dias**: os 6 dias da viagem na trilha do topo. Abre no dia de hoje quando a data está entre 7 e 12 de agosto de 2026.
- **Paraguai**: o dia de compras, a cota e uma calculadora de gastos em dólar.
- **Extras**: plano B e passeios para tempo livre.
- **Lista**: checklist de reservas, confirmações e mala, com estado salvo.
- **Contatos**: telefones, endereços e os dados dos voos.
- **A− A A+**: no cabeçalho, ajusta o tamanho da letra. A escolha fica salva.

## Detalhes técnicos

- HTML, CSS e JavaScript puro em um único `index.html`, sem build, sem dependências externas e sem rede em runtime.
- `manifest.json`, `sw.js` (service worker) e `icon.svg` habilitam o modo offline e o "adicionar à tela de início".
- Estado salvo em `localStorage` (tamanho de letra, checklist, calculadora e última aba), com fallback silencioso para memória.
- Caminhos relativos, para funcionar no subdiretório do GitHub Pages.

Para testar a seleção automática do dia fora do período da viagem, adicione `?date=2026-08-09` ao final da URL.

## Deploy

Publicado via GitHub Pages a partir da branch `main`, pasta raiz.

Link do Pages: _preencher após ativar o GitHub Pages nas configurações do repositório._

As informações vieram de guias de viagem e dados de mapas, não de fontes oficiais, e podem estar desatualizadas. Confirme horários e regras antes de cada passeio.
