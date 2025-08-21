<img width="1629" height="493" alt="image" src="https://github.com/user-attachments/assets/e56d080c-0284-400f-b947-b8453c20f934" />

## Texto enviado

pao, titulo, chao, xadres

## Correção sugerida pela API

paó, título, chao, xadres

## Correção esperada

pão, título, chão, xadrez

## Sugestão de retorno

```{
  "analysis": [
    {
      "sentence": "paó, título, chao, xadres",
      "errors": [
        {
          "type": "ortografia",
          "description": "A palavra 'paó' está incorreta. Provavelmente deveria ser 'pão'.",
          "suggested_correction": "pão"
        },
        {
          "type": "ortografia",
          "description": "A palavra 'chao' está incorreta. Deve ser 'chão', com acento.",
          "suggested_correction": "chão"
        },
        {
          "type": "ortografia",
          "description": "A palavra 'xadres' está incorreta. Deve ser 'xadrez', com 'z' no final.",
          "suggested_correction": "xadrez"
        }
      ],
      "comment": "Erros de ortografia em três palavras. Corrigir acentuação e grafia adequada."
    }
  ],
  "summary": {
    "total_sentences": 1,
    "sentences_with_errors": 1,
    "identified_errors": [
      "Erro ortográfico em 'paó'",
      "Erro ortográfico em 'chao'",
      "Erro ortográfico em 'xadres'"
    ],
    "general_observation": "A frase apresenta múltiplos erros de ortografia que precisam ser corrigidos para a forma correta das palavras."
  },
  "corrected_text": "pão, título, chão, xadrez"
}
```