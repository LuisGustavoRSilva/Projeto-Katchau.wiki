📄 Documentação do Front-End – Katchau e‑Commerce de Informática

🛠️ Tecnologias Utilizadas
HTML5: Estrutura das páginas

CSS3: Estilização personalizada

JavaScript Vanilla: Interatividade e lógica de frontend

Bootstrap 5: Framework CSS para componentes responsivos e layout

Font Awesome / Google Fonts: Ícones e tipografia

🗺️ Sitemap – Estrutura das Páginas
index.html               → Página Inicial
├─ hardware.html         → Hardware
├─ consoles.html         → Consoles
├─ perifericos.html      → Periféricos
├─ keys.html             → Keys
├─ computadores.html     → Computadores
├─ jogos.html            → Jogos
├─ produto.html          → Página de Produto
├─ mais_vendidos.html    → Mais Vendidos
├─ carrinho.html         → Carrinho de Compras
├─ usuario.html          → Usuário / Login
├─ contato-footer        → Contato (rodapé)
└─ info-footer           → Informações (rodapé)

📐 Organização dos Arquivos
/katchau/
│
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── img/
│   └── (imagens do site)
├── bootstrap/
│   └── (arquivos Bootstrap)
└── pages/
    ├── hardware.html
    ├── consoles.html
    ├── perifericos.html
    ├── keys.html
    ├── computadores.html
    ├── jogos.html
    ├── produto.html
    ├── mais_vendidos.html
    ├── carrinho.html
    ├── usuario.html
    └── contato.html

🧠 Aplicação dos Princípios SOLID no Front-End
✅ S – Responsabilidade Única (Single Responsibility Principle)
Cada página HTML tem uma única função específica.

Arquivos CSS e JS separados mantêm suas responsabilidades: estilo e comportamento, respectivamente.

✅ O – Aberto/Fechado (Open/Closed Principle)
Componentes Bootstrap e scripts JS são reutilizáveis e podem ser estendidos sem alterar o original.

✅ L – Substituição de Liskov (Liskov Substitution Principle)
Componentes reutilizáveis (como cards de produtos) seguem padrões que permitem substituição sem erros.

✅ I – Segregação de Interfaces (Interface Segregation Principle)
As funcionalidades da UI estão divididas em módulos pequenos e específicos (ex: login.js, carrinho.js).

✅ D – Inversão de Dependência (Dependency Inversion Principle)
A lógica principal do JS interage com elementos da DOM via eventos desacoplados, evitando dependência direta de estrutura HTML.

🧪 Boas Práticas e Testes Visuais
Responsividade garantida com Bootstrap Grid System

Semântica HTML5 aplicada para SEO e acessibilidade

Testado em navegadores modernos: Chrome, Firefox e Edge

Navegação intuitiva e layout consistente

📞 Contato & Contribuição
Este projeto está em desenvolvimento acadêmico e pode ser expandido. Caso queira contribuir ou dar sugestões, entre em contato pela seção de Contato do site (contato-footer).