# Shelton Car

Shelton Car
Site de venda de carros

Breve descrição: Shelton Car é um site estático para apresentação e venda de automóveis. A interface usa HTML, CSS e JavaScript para fornecer páginas de catálogo, detalhes de veículo e um carrinho de compras (front-end).

1. Descrição mais detalhada
Objetivo do site

Fornecer uma vitrine online para automóveis, permitindo que visitantes naveguem por veículos, visualizem detalhes e simulem um fluxo de compra (carrinho).
Público-alvo

Consumidores interessados na compra de carros e revenda de automóveis, principalmente usuários de dispositivos móveis e desktop que procuram uma experiência visual rápida e responsiva.
Funcionalidades oferecidas

Catálogo de veículos (páginas de listagem).
Página de detalhe do veículo com imagens e descrição (`carro-detalhes.html`).
Carrinho de compras (página `venda.html`) com interface para revisão de itens.
Páginas auxiliares: login (`login.html` se presente), contacto (`contact.html`), sobre (`about.html`).
Layout responsivo e uso de componentes de terceiros (ex.: sliders, lightbox).
Observação: O projeto, tal como está neste repositório, é um site estático — não inclui um back-end para processamento real de pedidos ou pagamentos. Integração com gateways de pagamento e persistência de pedidos requerem desenvolvimento adicional (API/serviços terceiros).

2. Tecnologias utilizadas

HTML5
CSS3
JavaScript (Vanilla)
Git & GitHub (para versionamento e hospedagem via GitHub Pages)
Bibliotecas incluídas na pasta `js/` e `css/` (ex.: jQuery, Bootstrap, slick, etc.)

3. Como executar o projeto localmente
Passo a passo (sem necessidade de instalar dependências):

Clone o repositório:
```powershell
cd C:\Users\administrator\Desktop
git clone https://github.com/sheltonbie-web/SheltonCar.git
cd SheltonCar
```
Abra a pasta do projeto no explorador de arquivos ou no seu editor.
Abra o ficheiro `index.html` no navegador (duplo clique) para uma visualização rápida.
Opcional — executar via servidor HTTP (recomendado para testar recursos que usam requisições):

```powershell
# Com Python 3
python -m http.server 8000
# Depois aceda a http://localhost:8000

# Ou com Node (npx)
npx http-server -p 8000
# Depois aceda a http://localhost:8000
```
4. Versão hospedada (GitHub Pages)
A versão publicada (se configurada) pode estar disponível em:

https://sheltonbie-web.github.io/SheltonCar

5. Estrutura de pastas do projeto
Exemplo da estrutura principal (principais ficheiros e pastas):

index.html
carro-detalhes.html
venda.html
services.html
contact.html
about.html
gallery.html
README.md
css/ (CSS adicional)
js/ (scripts principais)
images/ (imagens de veículos, ícones)
fonts/ (fontes e ícones)
vendor/ (bibliotecas de terceiros: jQuery, Bootstrap, slick, etc.)
Nota: A estrutura pode conter subpastas adicionais conforme o projecto.

6. Funcionalidades principais
Navegação por categorias e listagem de veículos.
Página de detalhe do veículo com galeria de imagens.
Carrinho de compras com listagem de itens selecionados e total (front-end).
Interface de login (página `login.html`) — apenas front-end, se presente.
Formulário de contacto (página `contact.html`) — pode ser integrado a serviços como Formspree/Netlify Forms.
Layout responsivo para dispositivos móveis e desktop.

7. Como aceder ao repositório e contribuir
Repositório: https://github.com/sheltonbie-web/SheltonCar
Para contribuir: crie um fork, faça alterações e submeta um pull request.

8. Autor
Shelton Bie

9. Licença
Este projeto é licenciado sob a licença MIT.
