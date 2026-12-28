# Carteira

App pessoal para acompanhar investimentos (ações, ETFs, REITs e cripto), sincronizada entre PC e iPhone.

- Valor de cada posição atualizado automaticamente com o preço de mercado (Yahoo Finance) e convertido para euros.
- Indicadores separados: capital líquido investido, não realizado, realizado (método FIFO), dividendos líquidos e resultado total; rentabilidade das escolhas (TWR) e TIR anual.
- Movimentos de compra, venda, dividendo, comissão e imposto, com validação (sem vendas sem unidades nem datas futuras).
- Exposição por setor (incluindo o interior dos ETFs), por classe de ativo, por ativo e por moeda, com alertas de concentração.
- Análise técnica (médias de 50/200 dias, RSI, MACD, suportes e resistências, volatilidade).
- Análise fundamental e sugestões de investimento com IA (Claude com pesquisa na web, com fontes).
- Dividendos: histórico detetado automaticamente, registo do valor líquido recebido, previsão para 12 meses e rendimento.
- Análise e sugestões de ETFs com dados lidos no justETF (TER, tamanho, replicação, distribuição, rentabilidade).
- Importação de extratos de corretoras (CSV, Excel, PDF ou imagem) com revisão antes de guardar.
- Exposição real por dentro dos ETFs (empresas e países), plano de investimento com distribuição alvo e sugestão mensal a partir do vencimento (via app dia.).
- Rentabilidade ponderada no tempo, TIR anual e comparação com o MSCI World / S&P 500 / FTSE All-World.
- Separação por corretora, página Favoritos (ETFs e ações para comprar no futuro), página Assinaturas (pagamentos que se repetem), calendário de dividendos e resultados, resumo semanal com IA.
- Notificações (Web Push): alertas de preço, variações fortes, dividendos (data ex e pagamento), resultados e resumo de domingo.
- Crescimento previsto: simulação a 5/10/20 anos com o histórico mensal de cada ativo (em euros, com dividendos), teste com os últimos 10 anos e comentário da IA.
- Independência financeira (FIRE): número FIRE pela regra dos 4% (ou 3,5%/3%), ano provável/pessimista/otimista em euros de hoje e efeito de investir mais 100 €/mês.
- Avisos de dados em falta (extratos por importar, compras repetidas, vendas sem compra, dividendos por registar).
- Respostas da IA num formato fixo (resumo, pontos positivos, riscos, o que acompanhar, sugestão), com cada frase marcada como facto, histórico, estimativa, opinião ou recomendação.
- Exportação JSON e CSV, importação com pré-visualização (nunca apaga), cópias de segurança automáticas diárias no servidor e recuperação seletiva; aviso de preços desatualizados.
- Tema claro e escuro; instalável no ecrã principal do iPhone.
- Versão 2 (Premium Finance): menu lateral recolhível com Painel, Carteira, Ativos, Movimentações, Dividendos, Análises, Exposição e plano, Análise de ativos, Sugestões IA, Simuladores e Configurações; botão para ocultar valores; cópia local de proteção (`cart.backup.v2`) feita na primeira abertura, com reposição em Configurações. Os cálculos e o formato dos dados não mudaram.

## Ficheiros

| Ficheiro | O que é |
|---|---|
| `index.html` | A app (GitHub Pages) |
| `worker.js` | O servidor (Cloudflare Worker `carteira-api`) |
| `manifest.webmanifest`, `icon-*.png` | Instalação no telemóvel |
| `testes.html` | Testes automáticos dos cálculos (abre no browser; corre a app só em memória, sem tocar nos teus dados) |

## Servidor (Cloudflare)

1. Workers & Pages › Create › Worker, com o nome `carteira-api`. Em «Edit code» cola o conteúdo de `worker.js` e faz Deploy.
2. Settings › Bindings › Add › D1 database: nome da variável `DB`, base de dados `carteira`.
3. Settings › Variables and Secrets › Add › Secret: `ANTHROPIC_API_KEY` com a chave da API da Anthropic.
4. Settings › Trigger events › Cron Triggers › Add: `*/15 * * * *` (notificações automáticas e resumo de domingo).
5. Opcional: `IA_LIMITE_DIA` (por omissão 40 pedidos de IA por dia) e `MODEL` (por omissão `claude-sonnet-5-5`).

Abrir `https://carteira-api.<subdomínio>.workers.dev` no browser deve mostrar `"ok":true` e `"ia":true`.

### Deploy automático

Cada push para `main` que mexa em `worker.js` publica o servidor pelo GitHub Actions (`.github/workflows/deploy.yml`, configuração em `wrangler.toml`).
Precisa, uma vez, dos segredos do repositório `CLOUDFLARE_API_TOKEN` (modelo «Edit Cloudflare Workers») e `CLOUDFLARE_ACCOUNT_ID` (Settings › Secrets and variables › Actions). Sem eles o deploy é saltado.

### Segurança do servidor

- Só os códigos pessoais que já existem na base são aceites. Para usar um código novo (por exemplo depois de «Gerar»), põe a variável `PERMITIR_NOVOS` = `1`, sincroniza uma vez e apaga a variável.
- 10 tentativas com códigos errados em 15 minutos bloqueiam esse endereço IP durante 1 hora.
- Teto diário global de pedidos à IA: `IA_LIMITE_GLOBAL` (por omissão 120), além do limite por código (`IA_LIMITE_DIA`).
- CORS só para `https://ricardojsilva11-art.github.io` (outras origens: variável `ORIGENS`, separadas por vírgulas).
- Pedidos com mais de 25 MB são recusados; todas as respostas levam cabeçalhos de segurança e `no-store`.

## Na app

Definições › endereço do servidor e código pessoal (botão «Gerar»). Usa o mesmo código no PC e no iPhone.

As análises e sugestões são geradas automaticamente a partir de fontes públicas e não são aconselhamento financeiro.
