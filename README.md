# Cozinha Sem Bagunça — vitrine

Página "link na bio" da marca Cozinha Sem Bagunça: https://cozinhasembagunca.github.io

## Como adicionar ou trocar produtos

Só o arquivo `produtos.json` muda. A página lê esse arquivo a cada visita.

```json
{
  "atualizado": "2026-12-10",
  "produtos": [
    {
      "nome": "Organizador de gaveta extensível para talheres",
      "categoria": "Gavetas",
      "loja": "Shopee",
      "preco": "R$ 34,90",
      "imagem": "https://...jpg",
      "link": "https://s.shopee.com.br/...",
      "destaque": true
    }
  ]
}
```

- `loja`: `Shopee`, `Mercado Livre` ou `Amazon`. O texto do botão sai daqui.
- `categoria`: vira filtro no topo quando houver 2 categorias ou mais.
- `destaque`: `true` em um produto só. Ele ocupa a largura toda, com o selo "Oferta do dia".
- `link`: sempre o **link de afiliado** gerado no painel de cada programa.
- `preco`: valor de referência. O rodapé avisa que o preço que vale é o da loja.

## Regras

- Todo link é de afiliado, e o rodapé da página traz o aviso (#publi, conforme o guia do CONAR de 2026).
- Nada de produto proibido pelas regras dos programas de afiliados.
# cozinhasembagunca.github.io
