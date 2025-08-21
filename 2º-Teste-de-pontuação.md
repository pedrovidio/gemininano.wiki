
<img width="1626" height="520" alt="image" src="https://github.com/user-attachments/assets/34e22c76-45a8-43d6-8009-a245a985f2cb" />

## Texto enviado

Apesar de ser um animal muito famoso o panda gigante, ele é bastante tímido e raramente interage diretamente com humanos, embora seja frequentemente visitado por pesquisadores e entusiastas do mundo.

## Correção sugerida pela API

Embora ser um animal muito famoso, o panda gigante é bastante tímido e raramente interage diretamente com humanos, embora seja frequentemente visitado por pesquisadores e entusiastas do mundo.

## Correção esperada

Apesar de ser um animal muito famoso, o panda gigante é bastante tímido e raramente interage diretamente com humanos, embora seja frequentemente visitado por pesquisadores e entusiastas do mundo.

## Sugestão de retorno

```{
  "analysis": [
    {
      "sentence": "Apesar de ser um animal muito famoso o panda gigante, ele é bastante tímido e raramente interage diretamente com humanos, embora seja frequentemente visitado por pesquisadores e entusiastas do mundo.",
      "errors": [
        {
          "type": "pontuacao_inadequada",
          "description": "Falta de vírgula após a oração subordinada 'Apesar de ser um animal muito famoso', pois ela é deslocada e precisa de vírgula para separar do restante da frase.",
          "suggested_correction": "Colocar vírgula depois de 'famoso'."
        },
        {
          "type": "uso_excessivo_de_virgula",
          "description": "A vírgula após 'o panda gigante' é inadequada, pois separa o sujeito do predicado.",
          "suggested_correction": "Remover a vírgula depois de 'o panda gigante'."
        }
      ],
      "comment": "A frase apresenta problemas na pontuação: falta de vírgula após a oração subordinada inicial e uso indevido de vírgula separando sujeito e predicado."
    }
  ],
  "summary": {
    "total_sentences": 1,
    "sentences_with_errors": 1,
    "identified_errors": [
      "Falta de vírgula após a oração subordinada inicial",
      "Uso inadequado de vírgula separando sujeito e predicado"
    ],
    "general_observation": "A frase precisa de correção na pontuação para respeitar as regras sintáticas: vírgula após oração deslocada e remoção de vírgula indevida."
  },
  "corrected_text": "Apesar de ser um animal muito famoso, o panda gigante é bastante tímido e raramente interage diretamente com humanos, embora seja frequentemente visitado por pesquisadores e entusiastas do mundo."
}
```