```mermaid
graph TD;
    A[Robotica Probabilistica] --> B[Modelagem de Incerteza];
    A --> C[Controle Automatico];
    A --> D[Planejamento de Movimento];
    A --> E[Sensoriamento e Percepcao];

    B --> F[Filtragem Bayesiana];
    B --> G[Algoritmo de Monte Carlo];

    C --> I[Controle Baseado em Probabilidade];
    C --> J[Planejamento Robusto];
    C --> K[Autonomia Adaptativa];

    D --> L[SLAM (Mapeamento e Localizacao Simultaneos)];
    D --> M[Navegacao com Incertezas];

    E --> O[Fusao de Sensores];
    E --> P[Deteccao de Obstaculos];
    E --> Q[Visao Computacional];

    O --> R[Sensor Ultrassonico];
    O --> S[Sensor Infravermelho];
    O --> T[Sensor de Camera];
    
    P --> U[Algoritmos de Eviacao de Obstaculos];
    Q --> V[Reconhecimento de Imagem];

    Arduino --> B;
    Arduino --> C;
    Arduino --> D;
    Arduino --> E;
```

