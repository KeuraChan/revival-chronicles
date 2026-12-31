# Revival Chronicles

### Acesse o site: **[keurachan.github.io/revival-chronicles](https://keurachan.github.io/revival-chronicles/)**

Página inicial do servidor de RPG **Revival Chronicles** e hub dos sites de **Aedrim**. É um site estático (HTML, CSS e um pequeno script para o convite do Discord, sem build nem dependências), publicado pelo GitHub Pages.

## Sites ligados ao hub

| Site | Endereço |
|---|---|
| Calendário | https://keurachan.github.io/calendario-aedrim/ |
| Criador de personagens | https://keurachan.github.io/criador-personagens-aedrim/ |
| Personagens | https://keurachan.github.io/personagens-aedrim/ |
| Missões oficiais | https://keurachan.github.io/quadro-missoes-aedrim/ |
| Quadro da taverna | https://keurachan.github.io/quadroMissoesRevival/ |

O hub só aponta para eles. Cada site continua no próprio repositório, e mudar um não exige mexer aqui.

## Estrutura dos arquivos

```
index.html             A página: abertura, aplicativos, servidor, Aedrim e convite do Discord
public/css/style.css   Todo o visual (cores no topo, adaptações para tablet e celular no fim)
public/img/            Imagens da página e os originais em PNG
public/fonts/          Fontes do site (a página usa a FairyDust, no nome Revival Chronicles)
```

## Como mudar

- **Acrescentar um aplicativo:** em `index.html`, copie um bloco `<a class="app">` inteiro e troque o endereço, a imagem e os textos. A imagem vai em `public/img/`, com uns 900 px de largura.
- **Avançar a campanha:** na seção `id="aedrim"`, atualize o título ("Aedrim no verão de 4900") e o último item da lista.
- **Convite do Discord:** os botões pegam sozinhos o convite atual do painel (widget) do servidor, então ele não expira. O painel precisa continuar ligado nas configurações do servidor, e é lá que se escolhe o canal em que o convite cai.
- **Imagem que aparece ao colar o link no Discord:** `public/img/previa-link.jpg`, com 1200 × 630.

As mudanças entram primeiro na branch `desenvolvimento`. O site no ar é a `main`.
