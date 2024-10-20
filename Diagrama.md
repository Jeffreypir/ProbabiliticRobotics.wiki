Abaixo é dado um resumo dos principais conceitos da robótica probabilística com ênfase em Arduíno.

```mermaid
graph TD;
    A[Robotica Probabilistica] --> B[Modelagem de Incerteza];
    A --> C[Controle Automatico];
    A --> D[Planejamento de Movimento];
    A --> E[Sensoriamento];

    B --> F[Filtragem Bayesiana];
    B --> G[Monte Carlo];

    C --> H[Controle Probabilistico];
    C --> I[Planejamento Robusto];

    D --> J[SLAM];
    D --> K[Navegacao];

    E --> L[Fusao de Sensores];
    E --> M[Deteccao de Obstaculos];

    Arduino --> A;

