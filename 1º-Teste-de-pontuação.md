<img width="1607" height="806" alt="image" src="https://github.com/user-attachments/assets/76b3ab03-068c-4b4b-8013-b033a4d308ce" />

## Texto enviado

A Amazônia, um bioma incrivelmente vasto e importante no planeta, abriga a maior floresta tropical contínua do mundo. Lar de inúmeras espécies de plantas, animais e povos indígenas, a região desempenha um papel crucial na regulação do clima global. Infelizmente, a floresta enfrenta ameaças constantes, como o desmatamento e as queimadas, principalmente devido a atividades agrícolas e mineração. Essas ações, além de causar a perda de biodiversidade, comprometem o futuro do planeta, pois a Amazônia é responsável por gerar grande parte do oxigênio que respiramos e influencia o ciclo da água. Proteger a floresta é fundamental para garantir a saúde do mundo e o bem-estar das futuras gerações, mas é necessário um esforço coordenado de todos os países envolvidos.

## Correção sugerida pela API

A Amazônia, um bioma incrivelmente vasto e importante no planeta, abriga a maior floresta tropical contínua do mundo. Lar de inúmeras espécies de plantas, animais e povos indígenas, a região desempenha um papel crucial na regulação do clima global. Infelizmente, a floresta enfrenta ameaças constantes, como o desmatamento e as queimadas, principalmente devido a atividades agrícolas e mineração. Essas ações, além de causar a perda de biodiversidade, comprometem o futuro do planeta, pois a Amazônia é responsável por gerar grande parte do oxigênio que respiramos e influencia o ciclo da água. Proteger a floresta é fundamental para garantir a saúde do mundo e o bem-estar das futuras gerações, mas é necessário um esforço coordenado de todos os países envolvidos.

## Correção esperada

A Amazônia, um bioma incrivelmente vasto e importante no planeta, abriga a maior floresta tropical contínua do mundo. Lar de inúmeras espécies de plantas, animais e povos indígenas, a região desempenha um papel crucial na regulação do clima global. Infelizmente, a floresta enfrenta ameaças constantes, como o desmatamento e as queimadas, principalmente devido a atividades agrícolas e à mineração. Essas ações, além de causar a perda de biodiversidade, comprometem o futuro do planeta, pois a Amazônia é responsável por gerar grande parte do oxigênio que respiramos e influencia o ciclo da água. Proteger a floresta é fundamental para garantir a saúde do mundo e o bem-estar das futuras gerações, mas é necessário um esforço coordenado de todos os países envolvidos.

## Sugestão de retorno

```{
  "analysis": [
    {
      "sentence": "A Amazônia, um bioma incrivelmente vasto e importante no planeta, abriga a maior floresta tropical contínua do mundo.",
      "errors": [],
      "comment": "Correto. Uso adequado da vírgula para isolar o aposto."
    },
    {
      "sentence": "Lar de inúmeras espécies de plantas, animais e povos indígenas, a região desempenha um papel crucial na regulação do clima global.",
      "errors": [],
      "comment": "Correto. A vírgula separa expressão reduzida de valor explicativo."
    },
    {
      "sentence": "Infelizmente, a floresta enfrenta ameaças constantes, como o desmatamento e as queimadas, principalmente devido a atividades agrícolas e mineração.",
      "errors": [
        {
          "type": "concordancia_regencia",
          "description": "Falta de crase em 'à mineração'.",
          "suggested_correction": "principalmente devido a atividades agrícolas e à mineração"
        }
      ],
      "comment": "Pontuação adequada. Apenas ajuste necessário na regência com crase."
    },
    {
      "sentence": "Essas ações, além de causar a perda de biodiversidade, comprometem o futuro do planeta, pois a Amazônia é responsável por gerar grande parte do oxigênio que respiramos e influencia o ciclo da água.",
      "errors": [],
      "comment": "Correto. Vírgulas bem utilizadas para separar expressão intercalada e oração explicativa."
    },
    {
      "sentence": "Proteger a floresta é fundamental para garantir a saúde do mundo e o bem-estar das futuras gerações, mas é necessário um esforço coordenado de todos os países envolvidos.",
      "errors": [],
      "comment": "Correto. Vírgula antes da conjunção adversativa 'mas' é obrigatória."
    }
  ],
  "summary": {
    "total_sentences": 5,
    "sentences_with_errors": 1,
    "identified_errors": [
      "Falta de crase em 'à mineração'"
    ],
    "general_observation": "Texto bem pontuado, com apenas um ajuste necessário na regência (uso da crase)."
  },
  "corrected_text": "A Amazônia, um bioma incrivelmente vasto e importante no planeta, abriga a maior floresta tropical contínua do mundo. Lar de inúmeras espécies de plantas, animais e povos indígenas, a região desempenha um papel crucial na regulação do clima global. Infelizmente, a floresta enfrenta ameaças constantes, como o desmatamento e as queimadas, principalmente devido a atividades agrícolas e à mineração. Essas ações, além de causar a perda de biodiversidade, comprometem o futuro do planeta, pois a Amazônia é responsável por gerar grande parte do oxigênio que respiramos e influencia o ciclo da água. Proteger a floresta é fundamental para garantir a saúde do mundo e o bem-estar das futuras gerações, mas é necessário um esforço coordenado de todos os países envolvidos."
}
```