# GLPI + OCS Inventory — Implantação em VPS

Documentação técnica da implantação de um ambiente GLPI (ITSM) integrado ao OCS Inventory, para atender dois departamentos de uma organização — TI e Manutenção — com fluxos de atendimento e visibilidade de chamados independentes.

## Contexto

O help desk existente não separava adequadamente os chamados por departamento, e o inventário de equipamentos era feito manualmente. O projeto envolveu subir a infraestrutura do zero em uma VPS, configurar o GLPI para os dois times e integrar o OCS Inventory para automatizar o cadastro de máquinas.

## Infraestrutura

Servidor VPS Linux, com stack Apache/Nginx + PHP ajustado (limites de upload e memória em `php.ini` para suportar anexos de chamados) e certificado SSL para tráfego criptografado. Banco de dados MySQL/MariaDB, com rotina de backup automatizado (dump do banco + arquivos da aplicação).

Parte do trabalho envolveu ir direto ao banco para resolver inconsistências que não apareciam pela interface — o que ajudou a entender melhor como o GLPI relaciona suas tabelas internamente.

## GLPI: separação por departamento

TI e Manutenção foram organizados em entidades e grupos distintos, de forma que cada equipe só visualiza os chamados do seu escopo. A atribuição de chamados por categoria foi automatizada via regras de negócio, e um bug de exibição de status — que aparecia após a triagem automática — foi identificado e corrigido.

Notificações de acompanhamento de chamados (followups) foram configuradas por SMTP, usando o módulo `queuednotification` do próprio GLPI para garantir o disparo.

## OCS Inventory

Servidor OCS configurado do zero, com agentes implantados nas estações de trabalho para coleta automática de hardware (CPU, memória, disco) e software instalado. A integração com o GLPI foi feita via plugin OCS Inventory NG, vinculando a abertura de chamados diretamente ao equipamento do usuário — eliminando o cadastro manual de ativos.

## Plugins avaliados

- **News**: usado para exibir avisos internos na tela inicial do sistema.
- **Wikit**: avaliado como base de conhecimento, mas descartado após identificar que depende de assinatura externa na plataforma Wikit.ai.

## Stack

Linux · Apache/Nginx · PHP · MySQL/MariaDB · GLPI · OCS Inventory · SMTP

---
*Repositório de documentação — sem código, credenciais ou dados internos da organização.*
