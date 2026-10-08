Requisitos de qualidade, restrições tecnológicas e operacionais do sistema:

* **RNF01 - Desempenho e Escalabilidade (Derivado de RU02 / RS02.1):** 
  * O sistema deve suportar picos de tráfego simultâneo correspondentes a uma comunidade de cerca de 5000 utilizadores, garantindo tempos de resposta inferiores a 2 segundos nas páginas principais.
* **RNF02 - Disponibilidade (Derivado de RU05 / RU07):** 
  * A plataforma deve assegurar uma taxa de disponibilidade de 99,9% durante os dias em que decorre o evento da LAN Party.
* **RNF03 - Segurança e Privacidade de Dados (Derivado de RU01 / RU03):** 
  * O armazenamento e tratamento de dados pessoais devem cumprir rigorosamente o Regulamento General de Proteção de Dados (RGPD), e todas as comunicações devem ser efetuadas sob protocolo seguro HTTPS.
* **RNF04 - Usabilidade e Responsividade:** 
  * A interface gráfica deve ser totalmente responsiva, adaptando-se de forma fluida a computadores, tablets e smartphones para a consulta rápida de resultados e horários.
* **RNF05 - Confiabilidade de Pagamentos (Derivado de RU03 / RS03.2):** 
  * As transações financeiras efetuadas por participantes externos não podem sofrer perda de integridade em caso de falhas de rede intermitentes, utilizando mecanismos de confirmação idempotentes.