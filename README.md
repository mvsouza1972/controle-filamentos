# Controle de filamentos

App em um único arquivo HTML para quem trabalha com impressão 3D: controla o estoque de filamento, registra as impressões, calcula o preço das peças e acompanha as vendas.

**App publicado:** https://claude.ai/artifact/9WN71tHs8hhCrAFAV8ZTuh

## Funcionalidades

- **Estoque**: rolos com código de 4 dígitos, cor (paleta ou seletor), material, peso, preço, marca, fornecedor, data de chegada e dados técnicos (vazão volumétrica, razão de fluxo, temperaturas, pressure advance…). Alerta de reposição por material.
- **Impressões**: tempo, gramas por rolo (multicor), preparo e extras. Cada impressão desconta o filamento do rolo. A foto da tela do fatiador preenche tempo e gramas automaticamente.
- **Peças**: galeria com foto da peça, foto da tela, custos detalhados, lucro previsto e peças disponíveis.
- **Vendas**: preço, custo, canal, cliente, taxas, impostos, frete e pagamento. Relatórios por mês, cliente, canal e peça.
- **Custos e margem**: energia, máquina, manutenção, mão de obra, falhas, embalagem, taxas, impostos, margem e outros custos (por hora, por peça ou por mês). Backup em JSON e exportação das vendas em CSV.

## Como funciona

O arquivo `index.html` roda como um app (artifact) no Claude. Lá ele salva os dados na conta do usuário, guarda fotos e usa o Claude para ler a foto da tela.

Aberto direto no navegador, fora do Claude, ele funciona em **modo local**: os dados ficam só naquele navegador (`localStorage`), e as fotos e a leitura automática ficam desativadas. Use o backup para não perder dados.

O modelo de dados está descrito num comentário no início do `index.html`.
