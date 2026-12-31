# Revival Chronicles

### Acesse o site: **[keurachan.github.io/revival-chronicles](https://keurachan.github.io/revival-chronicles/)**

Página inicial dos **aplicativos de Aedrim**, o mundo do servidor de RPG **Revival Chronicles**. É um site estático (HTML, CSS e um pequeno script para o convite do Discord, sem build nem dependências), publicado pelo GitHub Pages.

## Aplicativos na página

| Aplicativo | Endereço |
|---|---|
| Calendário | https://keurachan.github.io/calendario-aedrim/ |
| Criador de personagens | https://keurachan.github.io/criador-personagens-aedrim/ |
| Missões oficiais | https://keurachan.github.io/quadro-missoes-aedrim/ |
| Missões de tempo livre | https://keurachan.github.io/quadroMissoesRevival/ |
| Personagens | Em breve, sem link por enquanto |

A página só aponta para eles. Cada aplicativo continua no próprio repositório, e mudar um não exige mexer aqui.

## Estrutura dos arquivos

```
index.html             A página: portas dos aplicativos, uma vitrine de cada um e o convite do Discord
public/css/style.css   Todo o visual (cores no topo, adaptações para tablet e celular no fim)
public/img/            porta-* e brasao-* (portas), tela-* (telas reais dos aplicativos) e os originais em PNG
public/fonts/          Fontes do site (a página usa a FairyDust, no nome Revival Chronicles)
```

## Como mudar

- **Ligar o Personagens:** em `index.html`, siga o comentário `PERSONAGENS`. O endereço já está anotado lá.
- **Acrescentar um aplicativo:** em `index.html`, copie um bloco `<a class="porta">` inteiro e troque o endereço, a imagem e os textos. A imagem fica em pé, com uns 800 × 1600 px. Para dar uma vitrine a ele, copie também uma `<section class="vitrine">`.
- **Trocar a tela de um aplicativo:** substitua o `tela-*.webp` dele em `public/img/`, com uns 1700 px de largura.
- **Convite do Discord:** os botões pegam sozinhos o convite atual do painel (widget) do servidor. O painel precisa continuar ligado nas configurações do servidor, e é lá que se escolhe o canal em que o convite cai.
- **Imagem que aparece ao colar o link no Discord:** `public/img/previa-link.jpg`, com 1200 × 630.

As mudanças entram primeiro na branch `desenvolvimento`. O site no ar é a `main`.
