<img width="1620" height="521" alt="image" src="https://github.com/user-attachments/assets/86642302-b658-4c73-a7bc-252f2f971686" />

## Texto enviado

Hoj fui ao mercado fazer compras. Eu tinha que comprar pao, feijo, arroz, farinha, carne e legumes. Não comprei pão, pois não estava quentinho.

## Correção sugerida pela API

Hoje fui ao mercado fazer compras. Eu tinha que comprar pão, feijão, arroz, farinha, carne e legumes. Não comprei pão, pois não estava quentinho.

## Correção esperada

Correção da API está adequada.

## Sugestão de retorno

```{
  "analysis": [
    {
      "sentence": "Hoj fui ao mercado fazer compras. Eu tinha que comprar pao, feijo, arroz, farinha, carne e legumes. Não comprei pão, pois não estava quentinho.",
      "errors": [
        {
          "type": "ortografia",
          "description": "A palavra 'Hoj' está incorreta. Deve ser 'Hoje', com 'e' no final.",
          "suggested_correction": "Hoje"
        },
        {
          "type": "ortografia",
          "description": "A palavra 'pao' está incorreta. Deve ser 'pão', com acento.",
          "suggested_correction": "pão"
        },
        {
          "type": "ortografia",
          "description": "A palavra 'feijo' está incorreta. Deve ser 'feijão', com 'ã' e 'o' no final.",
          "suggested_correction": "feijão"
        }
      ],
      "comment": "O texto contém erros de ortografia simples (acentuação e letras faltando), mas a pontuação está adequada."
    }
  ],
  "summary": {
    "total_sentences": 1,
    "sentences_with_errors": 1,
    "identified_errors": [
      "Erro ortográfico em 'Hoj'",
      "Erro ortográfico em 'pao'",
      "Erro ortográfico em 'feijo'"
    ],
    "general_observation": "A frase está compreensível, mas precisa de correções ortográficas para seguir a norma padrão."
  },
  "corrected_text": "Hoje fui ao mercado fazer compras. Eu tinha que comprar pão, feijão, arroz, farinha, carne e legumes. Não comprei pão, pois não estava quentinho."
}
```