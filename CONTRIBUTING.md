# Contribuindo com o Grassary

Obrigado por querer contribuir! O Grassary é um glossário colaborativo de termos de gamedev — quanto mais gente adicionar, mais útil ele fica para toda a comunidade.

## Como funciona

Todos os termos ficam em um único arquivo: **`data/terms.json`**. Para adicionar um novo termo, você edita esse arquivo e abre um Pull Request.

## Passo a passo

1. **Fork** este repositório (botão "Fork" no canto superior direito do GitHub)
2. **Clone** o seu fork: `git clone https://github.com/SEU_USUARIO/grassary.git`
3. Abra o arquivo `data/terms.json`
4. Adicione o novo termo ao final do array (antes do `]` final), seguindo o schema abaixo
5. **Commit** e **push** para o seu fork
6. Abra um **Pull Request** descrevendo brevemente o termo adicionado

---

## Schema de um termo

```json
{
  "id": 35,
  "nameEn": "Nome do termo em inglês",
  "namePt": "Nome em português (ou tradução aproximada)",
  "category": "vfx",
  "emoji": "✨",
  "description": "Descrição clara e objetiva explicando o que é o termo, como funciona e quando é usado. Pode ter 2-4 frases.",
  "tags": ["palavra-chave-1", "palavra-chave-2", "sinônimo", "termo relacionado"],
  "dateAdded": "2024-03-01",
  "refs": [
    { "label": "Nome do link", "url": "https://exemplo.com" }
  ]
}
```

### Campos obrigatórios

| Campo | Tipo | Descrição |
|---|---|---|
| `id` | número | ID único. Use o próximo número disponível na lista. |
| `nameEn` | string | Nome do termo em inglês (é o nome principal). |
| `namePt` | string | Tradução ou nome em português. Se não houver, repita o inglês. |
| `category` | string | Uma das categorias listadas abaixo. |
| `emoji` | string | Um emoji representativo do termo. |
| `description` | string | Descrição explicando o que é, como funciona e quando usar. |
| `tags` | array de strings | Palavras-chave e sinônimos que ajudam a encontrar o termo na busca. Inclua variações, termos relacionados e palavras em PT e EN. |
| `dateAdded` | string | Data no formato `YYYY-MM-DD`. |
| `refs` | array | Links de referência. Pode ser `[]` vazio. |

---

## Categorias disponíveis

| Valor | Label |
|---|---|
| `vfx` | Efeitos Visuais |
| `mec` | Mecânicas |
| `audio` | Áudio |
| `ui` | UI / UX |
| `business` | Negócio |
| `design` | Design |
| `code` | Programação |
| `network` | Network |

Se o seu termo não se encaixa em nenhuma dessas categorias, abra uma issue sugerindo uma nova.

---

## Dicas para boas tags

As tags são o coração da busca semântica. Alguém pode procurar "sombra ao dar dash" e encontrar "Afterimage" por causa das tags. Pense em:

- Sinônimos em PT e EN
- O que o jogador *vê* ou *sente* ao usar a mecânica/efeito
- Termos técnicos e termos coloquiais
- Mecânicas ou efeitos relacionados

Exemplo de tags bem preenchidas para "Afterimage":
```json
["dash", "sombra", "rastro", "velocidade", "sprite", "alpha", "transparente", "ghost", "trail", "shadow effect"]
```

---

## Regras

- Não duplique termos já existentes (verifique antes de adicionar)
- O `id` deve ser único e sequencial
- A `description` deve ser factual e didática — não é lugar para opinião
- Refs são opcionais, mas bem-vindas (artigos, vídeos, documentação)
- Se o termo tem nome diferente em engines específicas (Unity, Godot, Unreal), mencione nas tags ou na descrição

---

## Template para copiar

```json
{
  "id": PRÓXIMO_ID,
  "nameEn": "",
  "namePt": "",
  "category": "",
  "emoji": "",
  "description": "",
  "tags": [],
  "dateAdded": "YYYY-MM-DD",
  "refs": []
}
```
