
<img width="1612" height="538" alt="image" src="https://github.com/user-attachments/assets/26529815-be85-4ad8-af6e-63eee02982f0" />


## Texto enviado

Eu fui ao mercado comprei frutas legumes e legumes deliciosos estava com vontade de comer algo refrescante e saudável mas esqueci o leite que eu preciso para preparar um chá saboroso e relaxante espero que ele apareça antes que eu termine de comer a salada.

## Correção sugerida pela API

Eu fui ao mercado e comprei frutas, legumes e legumes deliciosos. Tinha vontade de comer algo refrescante e saudável, mas esqueci o leite que eu preciso para preparar um chá saboroso e relaxante. Espero que ele apareça antes que eu termine de comer a salada.

## Correção esperada

Eu fui ao mercado, comprei frutas e legumes deliciosos. Estava com vontade de comer algo refrescante e saudável, mas esqueci o leite, que eu preciso para preparar um chá saboroso e relaxante. Espero que ele apareça antes que eu termine de comer a salada.

## Sugestão de retorno

```{
  "analysis": [
    {
      "sentence": "Eu fui ao mercado comprei frutas legumes e legumes deliciosos estava com vontade de comer algo refrescante e saudável mas esqueci o leite que eu preciso para preparar um chá saboroso e relaxante espero que ele apareça antes que eu termine de comer a salada.",
      "errors": [
        {
          "type": "falta_de_pontuacao",
          "description": "A frase é muito longa e não possui a devida separação por vírgulas e pontos, o que causa confusão na leitura.",
          "suggested_correction": "Separar as orações com vírgulas e pontos para dar clareza."
        },
        {
          "type": "repeticao",
          "description": "Repetição desnecessária da palavra 'legumes'.",
          "suggested_correction": "Remover a repetição de 'legumes'."
        }
      ],
      "comment": "A frase está completamente sem pontuação adequada e apresenta repetição. É necessário separar orações coordenadas e usar vírgulas para elementos de enumeração."
    }
  ],
  "summary": {
    "total_sentences": 1,
    "sentences_with_errors": 1,
    "identified_errors": [
      "Ausência total de pontuação (vírgulas e pontos)",
      "Repetição desnecessária da palavra 'legumes'"
    ],
    "general_observation": "A frase precisa de segmentação adequada (pontos e vírgulas) e remoção de repetição para ficar clara e coesa."
  },
  "corrected_text": "Eu fui ao mercado, comprei frutas e legumes deliciosos. Estava com vontade de comer algo refrescante e saudável, mas esqueci o leite, que eu preciso para preparar um chá saboroso e relaxante. Espero que ele apareça antes que eu termine de comer a salada."
}
```