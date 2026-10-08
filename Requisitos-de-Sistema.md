Requisitos técnicos e funcionais do sistema associados diretamente aos requisitos de utilizador:

### Agrupados por Requisito de Utilizador:

* **Para o RU01 (Registo na Plataforma):**
  * **RS01.1:** O sistema deve validar o formato do e-mail inserido e verificar se o domínio pertence à Universidade para classificar automaticamente como "Estudante" ou "Externo".
  * **RS01.2:** O sistema deve armazenar as credenciais e dados de perfil de forma encriptada na base de dados.

* **Para o RU02 (Inscrição na LAN Party):**
  * **RS02.1:** O sistema deve limitar o número total de inscrições ativas até ao limite máximo previsto (cerca de 5000 inscrições).
  * **RS02.2:** O sistema deve emitir um comprovativo digital (ex: QR Code ou ID único de inscrição) após a submissão bem-sucedida.

* **Para o RU03 (Pagamento de Inscrição):**
  * **RS03.1:** O sistema deve integrar-se com uma API de pagamentos externa para processar transações de participantes externos.
  * **RS03.2:** O sistema deve atualizar automaticamente o estado da inscrição para "Confirmada" apenas após receber a confirmação de sucesso do pagamento.

* **Para o RU04 (Inscrição em Torneios):**
  * **RS04.1:** O sistema deve validar se o participante possui uma inscrição ativa na LAN Party antes de permitir a subscrição num torneio.
  * **RS04.2:** O sistema deve gerir os limites máximos de vagas por torneio e fechar as inscrições automaticamente quando esgotarem.

* **Para o RU05 e RU06 (Consulta de Resultados):**
  * **RS05.1:** O sistema deve disponibilizar endpoints otimizados para atualizar os dados dos placares e resultados com latência mínima (tempo real).
  * **RS06.1:** O sistema deve arquivar automaticamente os dados dos quadros de torneios terminados numa tabela de histórico acessível publicamente.

* **Para o RU07 (Gestão e Configuração de Torneios):**
  * **RS07.1:** O sistema deve disponibilizar um painel administrativo restrito a utilizadores com o perfil de "Organizador" ou "Administrador".
  * **RS07.2:** O sistema deve registar em *log* todas as alterações manuais de resultados efetuadas pela organização.