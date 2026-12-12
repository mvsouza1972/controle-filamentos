# Controle de filamentos

App em um único arquivo HTML para quem trabalha com impressão 3D: controla o estoque de filamento, registra as impressões, calcula o preço das peças e acompanha as vendas.

**App publicado:** https://claude.ai/artifact/9WN71tHs8hhCrAFAV8ZTuh

## Funcionalidades

- **Estoque**: rolos com código de 4 dígitos, cor (paleta ou seletor), material, peso, preço, marca, fornecedor, data de chegada e dados técnicos (vazão volumétrica, razão de fluxo, temperaturas, pressure advance…). Alerta de reposição por material. Acessórios (correntes, ímãs, argolas…) com custo unitário e estoque.
- **Impressoras**: cadastro de cada máquina com consumo, preço, vida útil e manutenção. Mostra o custo por hora, as horas impressas e quanto da vida útil já foi usado.
- **Impressões**: cada peça é dividida em partes, e cada parte tem sua impressora, seus rolos, seu tempo e o print da tela (que preenche tempo e gramas automaticamente). Acessórios por peça. Desconta filamento e acessórios do estoque.
- **Placas compartilhadas**: uma impressão com peças diferentes na mesma placa. O filamento sai do estoque uma vez, e o custo é dividido entre as peças (por % ou em partes iguais).
- **Peças**: galeria com foto da peça, prints das telas, custo por impressora, lucro previsto e peças disponíveis.
- **Vendas**: preço, custo, canal, cliente, taxas, impostos, frete e pagamento. Relatórios por mês, cliente, canal e peça.
- **Orçamento e compras**: orçamento para o cliente em imagem ou PDF, lista de compras do que está acabando e leitura de tempo e gramas do arquivo 3MF fatiado.
- **Custos e margem**: energia, mão de obra, falhas, embalagem, taxas, impostos, margem e outros custos (por hora, por peça ou por mês). Backup em JSON e exportação das vendas em CSV.

## Como funciona

O arquivo `index.html` roda como um app (artifact) no Claude. Lá ele salva os dados na conta do usuário, guarda fotos e usa o Claude para ler a foto da tela.

Aberto direto no navegador, fora do Claude, ele funciona em **modo local**: os dados ficam só naquele navegador (`localStorage`), e as fotos e a leitura automática ficam desativadas. Use o backup para não perder dados.

O modelo de dados está descrito num comentário no início do `index.html`.

## Acesso com conta Google (fora do Claude)

Hospedado fora do Claude (por exemplo, no GitHub Pages), o app pode usar o **Firebase**: login com Google e dados na nuvem. Só entram as contas liberadas na aba **Acesso**, que aparece apenas para o responsável.

1. Crie um projeto em https://console.firebase.google.com
2. Em **Authentication → Método de login**, ative **Google**. Em **Configurações → Domínios autorizados**, adicione o domínio onde o app fica (ex.: `mvsouza1972.github.io`).
3. Em **Firestore Database**, crie o banco e, na aba **Regras**, cole o conteúdo de `firestore.rules`, trocando `SEU_EMAIL@gmail.com` pelo e-mail do responsável.
4. Em **Configurações do projeto → Seus apps**, registre um app Web e copie `apiKey`, `authDomain`, `projectId` e `appId` para a constante `FB` no início do script do `index.html`.
5. O responsável entra primeiro e libera os outros e-mails na aba **Acesso**.

As chaves do `FB` não são secretas: quem protege os dados são as regras do Firestore.
