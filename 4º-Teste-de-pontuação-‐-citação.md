<img width="1621" height="521" alt="image" src="https://github.com/user-attachments/assets/f9482b92-7853-49ba-9c3b-87718b9b4b66" />

## Texto enviado

A vida, como disse Machado de Assis: - é um palco onde a gente tenta interpretar o papel de todos os outros, mas raramente encontra a sua verdadeira história.

## Correção sugerida pela API

A vida, como disse Machado de Assis, é um palco onde a gente tenta interpretar o papel de todos os outros, mas raramente encontra a sua verdadeira história.

## Correção esperada

Correção da API está adequada.

## Sugestão de retorno

```{
  "analysis": [
    {
      "sentence": "A vida, como disse Machado de Assis: - é um palco onde a gente tenta interpretar o papel de todos os outros, mas raramente encontra a sua verdadeira história.",
      "errors": [
        {
          "type": "uso_inadequado_de_sinais",
          "description": "Uso incorreto do sinal de dois pontos seguido de hífen. O correto é usar apenas os dois pontos ou travessão para indicar a citação, não ambos juntos.",
          "suggested_correction": "Substituir ': -' por apenas ':' ou por '—'."
        }
      ],
      "comment": "A frase apresenta um erro no uso da pontuação para introduzir a citação. O padrão correto é utilizar apenas os dois pontos ou apenas o travessão."
    }
  ],
  "summary": {
    "total_sentences": 1,
    "sentences_with_errors": 1,
    "identified_errors": [
      "Uso incorreto de ': -' para introduzir citação"
    ],
    "general_observation": "Para introduzir uma citação, deve-se usar dois pontos (:) ou travessão (—), mas não os dois juntos."
  },
  "corrected_text": "A vida, como disse Machado de Assis: é um palco onde a gente tenta interpretar o papel de todos os outros, mas raramente encontra a sua verdadeira história."
}
```