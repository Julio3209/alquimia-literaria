# 📚 Alquimia Literária

> *"Somente a leitura tem o poder de transformar o conhecimento comum em algo tão precioso como o ouro."*

Biblioteca digital gratuita: explore o acervo, leia no navegador, baixe os livros, favorite e avalie. Aplicação web em **JavaScript puro** sobre **Firebase** (Authentication, Cloud Firestore e Hosting).

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![Firestore](https://img.shields.io/badge/Cloud_Firestore-FFA611?logo=firebase&logoColor=white)

🔗 **Acesse o site:** https://alquimialit3vbb.web.app/

![Página inicial da Alquimia Literária](docs/img/01-home.png)

---

## Sumário

1. [Sobre o projeto](#-sobre-o-projeto)
2. [Funcionalidades](#-funcionalidades)
3. [Stack](#-stack)
4. [Arquitetura](#-arquitetura)
5. [Modelo de dados](#-modelo-de-dados)
6. [Autenticação e segurança](#-autenticação-e-segurança)
7. [Decisões técnicas](#-decisões-técnicas)
8. [Interface, responsividade e acessibilidade](#-interface-responsividade-e-acessibilidade)
9. [Capturas de tela](#-capturas-de-tela)
10. [Desafios e aprendizados](#-desafios-e-aprendizados)
11. [Limitações e próximos passos](#-limitações-e-próximos-passos)
12. [Equipe e contexto acadêmico](#-equipe-e-contexto-acadêmico)

---

## 📖 Sobre o projeto

A **Alquimia Literária** é uma biblioteca digital desenvolvida como **projeto escolar** no curso de **Informática** do **CEEPTIC - Bahia**, para apresentação em sala. Foi construída em **um mês** e obteve a **nota máxima** nas apresentações.

Todos os livros são gratuitos. Qualquer visitante navega pelo acervo; com uma conta gratuita, o leitor lê no navegador, baixa o arquivo, favorita e avalia. Não há prazo de devolução nem multa. Uma área de doação voluntária via Pix ajuda a manter o site no ar.

O projeto é composto por **3 páginas** (`index.html`, `login.html` e `pagin.html`), sem framework e sem etapa de build: o navegador carrega HTML, CSS e módulos JavaScript, e o Firebase cuida de autenticação, dados e hospedagem.

## ✨ Funcionalidades

### Leitor
- **Busca** por título, autor, gênero ou ano, com normalização de acentos e caixa
- **Filtros por gênero** (chips), **ordenação** (ordem do acervo, A–Z, mais recentes, mais antigos, mais bem avaliados) e paginação progressiva ("Ver mais livros")
- Janela de **detalhes do livro**: capa, sinopse, ficha técnica e avaliações
- **Leitor digital** integrado, com temas *claro*, *sépia* e *noite* e ajuste de tamanho da letra (preferências salvas no navegador)
- **Favoritos** e área "Minha estante"
- **Avaliações** de 1 a 5 estrelas com comentário e média por livro
- Cadastro, login, **recuperação de senha** por e-mail e edição do nome de exibição
- **Doações via Pix**: código "copia e cola" e QR Code

### Administração
- Painel restrito com três áreas: **cadastro/edição de livros**, **gerenciamento do acervo** e **portal da vitrine**
- Código do livro **sequencial e automático**
- Prévia do cartão do livro enquanto o formulário é preenchido
- Capa por link ou por **upload**, com redimensionamento e compressão no navegador
- Controle de quais livros aparecem na **vitrine animada** da página inicial
- Troca da imagem do "portal" da vitrine sem alterar código

### Plataforma
- Atualização do acervo **em tempo real** em todas as páginas abertas
- **Modo offline**: acervo embutido e aviso visual caso o Firebase não carregue
- Capa gerada automaticamente em **SVG** para livros sem imagem
- Logo com **três níveis de contingência** (link, arquivo local e monograma "AL")

## 🛠️ Stack

| Camada | Tecnologia |
|---|---|
| Marcação, estilo e lógica | HTML5, CSS3 e JavaScript (ES6+, módulos nativos), sem frameworks |
| Autenticação | Firebase Authentication (e-mail e senha) |
| Banco de dados | Cloud Firestore (NoSQL, documentos e coleções) |
| Hospedagem | Firebase Hosting (HTTPS e CDN) |
| SDK Firebase | Modular v10, carregado por `import()` dinâmico via CDN |
| QR Code do Pix | QRCode.js |
| Tipografia | Google Fonts: Fraunces (títulos) e Hanken Grotesk (interface) |

## 🏗️ Arquitetura

```mermaid
flowchart LR
    V[Visitante ou leitor] --> H[Firebase Hosting<br/>HTML, CSS e JS]
    H --> A[Firebase Authentication]
    H --> F[(Cloud Firestore)]
    F -- onSnapshot --> H
    R[Regras de segurança] --- F
```

**Organização das páginas**

| Arquivo | Papel |
|---|---|
| `index.html` | Página pública: hero, vitrine animada, "como funciona", acervo, doação e contato |
| `login.html` | Entrar, criar conta e redefinir senha; redireciona de volta ao ponto de origem |
| `pagin.html` | Área do leitor, com rotas por *hash*: acervo, estante, doações, perfil e administração |

**Fluxo de inicialização** (comum às páginas)

1. Monta cabeçalho, modais e botão de voltar ao topo.
2. Exibe imediatamente o **acervo embutido**, sem esperar a rede.
3. Carrega o SDK do Firebase por `import()` dinâmico, com **limite de tempo** (`Promise.race`). Se falhar, o site segue em modo offline.
4. Carrega acervo e avaliações do Firestore e registra o observador de sessão (`onAuthStateChanged`).
5. Assina a coleção de livros com `onSnapshot` para refletir mudanças ao vivo.

**Padrões de código**
- **Delegação de eventos**: cliques e envios de formulário são tratados por um único *listener* no documento, com *handlers* registrados por nome (`data-acao`, `data-form`).
- **Estado centralizado** em um objeto único (usuário, perfil, acervo, avaliações, favoritos).
- **Roteamento por hash** na área do leitor, com `hashchange` e controle de abas.
- **Renderização por templates** de string com escape de HTML em todo dado dinâmico.

## 🗄️ Modelo de dados

| Coleção | Documento | Campos principais |
|---|---|---|
| `livros` | `{codigo}` | `codigo`, `titulo`, `autor`, `genero`, `ano`, `paginas`, `editora`, `idioma`, `isbn`, `sinopse`, `capa`, `linkDownload`, `destaque`, `criadoEm` |
| `usuarios` | `{uid}` | `nome`, `email`, `criadoEm`, `favoritos[]` |
| `avaliacoes` | `{livroId}_{uid}` | `livroId`, `uid`, `nome`, `nota`, `comentario`, `data` |
| `config` | `site` | `imagemPortal`, `atualizadoEm` |

Pontos de projeto:
- O ID da avaliação combina livro e usuário, o que garante **uma avaliação por leitor por livro** e permite atualizar a própria nota sem duplicar registros.
- A média das notas é calculada no cliente a partir das avaliações carregadas.
- Imagens enviadas pelo administrador são armazenadas como *data URL* comprimida dentro do documento, respeitando o limite de tamanho do Firestore.

## 🔐 Autenticação e segurança

- **Firebase Authentication** com e-mail e senha: cadastro, login, logout e redefinição de senha por e-mail. Mensagens de erro traduzidas e tratadas por código.
- **Regras de segurança do Firestore** versionadas junto ao projeto, com princípio de menor privilégio:
  - acervo e avaliações com **leitura pública**;
  - escrita no acervo e nas configurações **restrita ao administrador**;
  - perfil e dados pessoais acessíveis apenas ao **próprio dono**;
  - cada leitor escreve somente a **própria avaliação**, com a nota validada pelo banco;
  - o perfil de administrador é definido fora do site, nunca pelo formulário do usuário.
- **Redirecionamento seguro** após o login: o parâmetro `voltar` só aceita caminhos internos do próprio site.
- **Prevenção de XSS**: todo texto vindo do banco ou do usuário passa por função de escape antes de entrar no HTML.
- Interface com **verificação de papel**: a aba de administração só é exibida e acessível a quem tem a permissão, e o banco valida a operação independentemente da interface.

## 🧠 Decisões técnicas

### Firestore em tempo real sem redesenhos desnecessários
O `onSnapshot` dispara a cada mudança na coleção. Para evitar redesenhar a tela à toa, o app calcula uma **assinatura** (JSON dos campos relevantes de cada livro) e só atualiza a interface quando ela muda.

### Cadastro com código sequencial em transação
O código do novo livro é o próximo da sequência. A criação usa `runTransaction`: dentro da transação, o app verifica se o documento candidato já existe e avança até achar um código livre, **sem nunca sobrescrever um livro existente**, mesmo com dois administradores cadastrando ao mesmo tempo.

### Resiliência: Firebase indisponível
- Importação dinâmica do SDK com *timeout*.
- Acervo padrão embutido, usado enquanto o banco carrega ou se ele falhar.
- Faixa de aviso "modo offline" e mensagens claras nos formulários de login.

### Busca com normalização
Termos e campos passam por `normalize("NFD")` e remoção de diacríticos, de modo que "cortico" encontra "O Cortiço". Há busca em todos os campos ou em um campo específico.

### Pix "copia e cola" gerado no navegador
O payload segue o padrão **BR Code (EMV)**: campos montados em formato **TLV** (identificador, tamanho e valor) e fechados com o checksum **CRC16-CCITT**. O mesmo payload alimenta o QR Code e o campo de cópia. O pagamento é feito direto no app do banco do doador, sem passar pelo site.

### Compressão de imagens no cliente
O upload de capas e da imagem do portal usa `FileReader` e `<canvas>`: a imagem é recortada na proporção desejada (400×600 para capas, 600×800 para o portal), e a qualidade JPEG é reduzida em passos até caber no limite de tamanho.

### Vitrine animada com `requestAnimationFrame`
As capas percorrem a vitrine da direita para a esquerda e **pausam** ao centralizar cada uma. O efeito de destaque (escala, elevação e opacidade) é calculado pela distância ao centro, com *easing* suave.
- O trilho é duplicado para criar **rolagem infinita** sem salto visível.
- Um `IntersectionObserver` **pausa a animação** quando a vitrine sai da tela.
- A animação para ao passar o mouse ou receber foco.
- Com `prefers-reduced-motion`, a vitrine vira uma faixa estática e rolável.

### Capas geradas em SVG
Livros sem imagem (ou com link quebrado) recebem uma capa em SVG gerada por código: paleta escolhida por *hash* do título, quebra de linha automática e moldura dourada. O fallback é acionado pelo evento `error` da imagem.

### Leitor digital
Livros com arquivo PDF são exibidos em um `<iframe>` no próprio leitor, com link alternativo caso o navegador bloqueie a exibição. As escolhas de tema e tamanho de letra são persistidas em `localStorage`.

## 🎨 Interface, responsividade e acessibilidade

- Identidade visual **verde e dourado**, definida por **variáveis CSS** (tokens de cor, fonte e sombra).
- Layout com **CSS Grid** e **Flexbox**, `clamp()` para tipografia fluida e *breakpoints* para celular, tablet e desktop; menu "hambúrguer" em telas pequenas.
- Cabeçalho fixo que ganha fundo sólido ao rolar; abas *sticky* na área do leitor.
- **Acessibilidade**: HTML semântico, `aria-label`, `aria-expanded`, `role="dialog"` e `aria-modal` nos modais, `aria-live` nos avisos e na contagem de resultados, foco visível, fechamento de modais com `Esc` e respeito a `prefers-reduced-motion`.
- Carregamento: fontes com `preload`, imagens com `loading="lazy"` e `decoding="async"`.
- Retorno ao usuário por *toasts* de sucesso e erro, esqueletos de carregamento e estados vazios.

## 🖼️ Capturas de tela

| Acervo e filtros | Detalhes do livro |
|---|---|
| ![Acervo](docs/img/02-acervo.png) | ![Detalhes do livro](docs/img/03-livro.png) |

| Leitor digital | Login e cadastro |
|---|---|
| ![Leitor](docs/img/04-leitor.png) | ![Login](docs/img/05-login.png) |

| Doações via Pix | Painel administrativo |
|---|---|
| ![Doações](docs/img/06-doacoes.png) | ![Administração](docs/img/07-admin.png) |

## 💡 Desafios e aprendizados

- **Regras de segurança do Firestore** foram o maior desafio: definir quem lê e escreve cada coleção, impedir elevação de privilégio, validar dados no próprio banco e entender que a interface não é uma barreira de segurança, apenas conveniência.
- **Concorrência e consistência**: usar transações para gerar códigos sequenciais sem conflito.
- **Dados em tempo real**: ouvir mudanças do banco sem causar redesenhos e perda de estado nos formulários.
- **Organização em JavaScript puro**: manter estado, rotas e componentes sem framework, com delegação de eventos e templates.
- **Detalhes de produto**: resiliência a falhas de rede, acessibilidade e experiência em celulares.

## 🚧 Limitações e próximos passos

- Extrair o núcleo compartilhado para módulos `.js` reutilizados pelas três páginas, em vez de repetí-lo em cada uma.
- Adicionar testes automatizados (regras do Firestore com o *emulator suite* e testes de interface).
- Ativar o **Firebase App Check** e ampliar a validação de dados nas regras.
- Armazenar capas no Firebase Storage em vez de *data URL* no documento.
- Leitor próprio com marcação de progresso e retomada de leitura.
- Confirmação de e-mail no cadastro.

## 👥 Equipe e contexto acadêmico

Projeto desenvolvido em equipe:

- Amanda Pereira
- Júlio César
- Maria Beatriz
- Patrick Barros

**CEEPTIC - Bahia · Curso de Informática · INF 3VB**

### Observações

- Projeto **sem fins lucrativos**, feito para fins acadêmicos.
- Capas e arquivos dos livros são carregados de links externos e pertencem aos seus respectivos titulares.
- Este repositório apresenta o projeto (descrição técnica, arquitetura e capturas de tela). O código-fonte não está disponível publicamente.
