# Gerador de landing page (barbearia e afins)

Você preenche **`site.json`** e roda **`node gerar.js`**: o `index.html` sai pronto, mobile first, com botão de WhatsApp, preços, depoimentos e mapa.

Exemplo publicado: https://felipecunhagestao.github.io/cerrado-barber-club/

## Como usar

1. Instale o [Node.js](https://nodejs.org) (qualquer versão 18 ou mais nova). Não precisa de `npm install`.
2. Edite `site.json`. No VS Code, o arquivo tem autocompletar e explicação de cada campo (vem de `site.schema.json`).
3. Gere o site:

   ```
   node gerar.js
   ```

   Para gerar sozinho toda vez que salvar o JSON:

   ```
   node gerar.js --watch
   ```

4. Abra `index.html` no navegador para conferir.

Se algum campo estiver errado, o gerador não escreve nada e diz exatamente o que corrigir, por exemplo:

```
✗ site.json tem 2 problema(s):
  - "whatsapp.numero" deve ter 55 + DDD + número (12 ou 13 dígitos). Recebido: 4 dígitos.
  - "diferenciais[0].icone" = "foguete" não existe. Use: relogio, cafe, carro, ...
```

## Vários clientes

Mantenha um JSON por cliente e gere cada um numa pasta:

```
node gerar.js clientes/navalha.json --saida sites/navalha
```

A pasta de saída recebe `index.html` e `style.css`, pronta para subir em qualquer hospedagem estática.

## O que dá para mudar no JSON

| Campo | O que faz |
|---|---|
| `negocio` | Nome, parte em itálico (`complemento`), cidade |
| `cores.destaque` | Cor da marca. As variações claras/escuras e a cor do texto dos botões são calculadas sozinhas |
| `cores.*` | `fundo`, `fundoAlternativo`, `cartao`, `borda`, `texto`, `textoSuave` (opcionais) |
| `tema` | `"escuro"` ou `"claro"`: base usada para as cores que você não definir |
| `fontes` | `"classico"`, `"elegante"`, `"moderno"`, `"forte"` ou `{ "titulos", "texto", "url" }` do Google Fonts |
| `whatsapp` | Número (aceita `+55 (34) 99999-9999`) e mensagem pronta |
| `hero` | Chamada principal, texto, números de destaque |
| `diferenciais` | Faixa com ícones: `relogio`, `cafe`, `carro`, `estrela`, `tesoura`, `cartao`, `wifi`, `local`, `arCondicionado`, `crianca`, `calendario`, `presente` |
| `seo` | Título e descrição do Google. Com `url` (endereço público) e `imagem` (1200x630, ex.: `og.jpg`), o link mostra foto quando mandado no WhatsApp |
| `demo` | Só para sites de exemplo: faixa no topo com link para o **seu** WhatsApp (`texto`, `numero`, `botao`, `mensagem`, `credito`). Apague no site de um cliente |
| `servicos`, `precos`, `depoimentos`, `localizacao`, `chamadaFinal` | Seções opcionais: apague do JSON e elas somem da página e do menu |

Cada plano em `precos.planos` pode ter sua própria mensagem de WhatsApp (`mensagem`).

## Publicar no GitHub Pages

Depois de gerar, envie as mudanças:

```
git add .
git commit -m "Atualiza site"
git push
```

O GitHub Pages publica o `index.html` da branch `main` em cerca de 1 minuto.

## Arquivos

- `site.json`: os dados (é o único arquivo que você precisa editar)
- `site.schema.json`: regras e explicações dos campos, usadas pelo editor
- `gerar.js`: o gerador
- `style.css`: o visual (cores e fontes vêm do JSON)
- `index.html`: **gerado**, não edite à mão
