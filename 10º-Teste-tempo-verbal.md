<img width="1625" height="676" alt="image" src="https://github.com/user-attachments/assets/3298fc0c-ba9d-4e1a-b796-ba7655dfee31" />

## Texto enviado

Agora são 12hs. Eu comeram batata frita hoje as 11hs.

## Correção sugerida pela API

Agora são 12h. Eu comi batata frita hoje às 11h.

## Correção esperada

Correção da API está adequada.

## Sugestão de retorno

```{
  "analysis": [
    {
      "sentence": "Agora são 12hs.",
      "errors": [
        "Uso incorreto de 'hs'. O correto é 'h' para horas.",
        "Formato de horário pode ser melhorado para '12h' ou '12h00'."
      ],
      "comment": "A frase está correta no sentido, mas possui erro no uso da abreviação de horas."
    },
    {
      "sentence": "Eu comeram batata frita hoje as 11hs.",
      "errors": [
        "Concordância verbal incorreta: 'comeram' deve ser 'comi'.",
        "Preposição incorreta: 'as' deve ser 'às' (com crase).",
        "Uso incorreto de 'hs'; deve ser 'h'."
      ],
      "comment": "A frase contém erro de concordância verbal, ausência de crase e erro na abreviação de horas."
    }
  ],
  "summary": {
    "total_sentences": 2,
    "sentences_with_errors": 2,
    "identified_errors": [
      "Uso incorreto de 'hs' em ambos os casos.",
      "Erro de concordância verbal: 'comeram' → 'comi'.",
      "Erro de crase: 'as' → 'às'."
    ],
    "general_observation": "O texto apresenta erros na escrita do horário, na concordância verbal e no uso de crase."
  },
  "corrected_text": "Agora são 12h. Eu comi batata frita hoje às 11h."
}
```