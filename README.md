# desafio-dio-python
Documentacao educacional e defensiva de laboratorio em Python, com foco em deteccao, mitigacao, recuperacao e conscientizacao.

# Simulação Educacional de Ameaças em Python (Visão Defensiva)

> *Aviso de Segurança e Escopo:* Este repositório tem finalidade estritamente educacional. Os estudos foram conduzidos em ambiente local isolado e controlado, utilizando apenas arquivos fictícios de laboratório. Por questões de segurança e conformidade com políticas da plataforma, *scripts operacionais completos, rotinas de evasão/furtividade, chaves e mecanismos de exfiltração não são publicados aqui*.

## Objetivo do Desafio
Documentar, de forma conceitual e defensiva, o funcionamento de ameaças como ransomware e keylogger em laboratório, com foco em detecção, mitigação, recuperação de dados e conscientização.

## 1. Ransomware Simulado (Análise Conceitual)
- *Escopo:* Em pasta de teste isolada com arquivos fictícios, foi avaliado o ciclo conceitual de bloqueio de acesso via criptografia simétrica, geração de aviso de recuperação e reversão controlada mediante chave de laboratório.
- *Restrição de Publicação:* A implementação completa, artefatos cifrados e arquivos de chave foram omitidos para evitar exposição de código de alto risco.

## 2. Keylogger Simulado (Análise Conceitual e Defensiva)
- *Escopo:* Tratado apenas em nível arquitetural e defensivo (sem código de captura, ocultação de janela ou envio automático por e-mail).
- *Funcionamento em Alto Nível:* Em laboratório, o conceito envolve monitorar eventos de entrada do teclado para compreender como hooks globais e gravação persistente se diferenciam de aplicações legítimas.
- *Detecção e Controles:* Monitoramento comportamental por EDR/antivírus, princípio do privilégio mínimo, controle de execução de scripts não assinados, MFA resistente a phishing e alertas para conexões de saída inesperadas.

## 3. Medidas de Defesa e Mitigação
- *Antivírus e EDR:* Manter proteção em tempo real ativa, com detecção comportamental, bloqueio de alterações em massa de arquivos e proteção de pastas críticas.
- *Firewall e Segmentação:* Restringir conexões externas não autorizadas e isolar ambientes de teste em redes controladas ou sandboxes.
- *Backups e Recuperação:* Manter cópias offline ou imutáveis e testar a restauração periodicamente para reduzir o impacto de incidentes.

## 4. Reflexão e Conscientização do Usuário
- *Links e mensagens:* Evitar clicar em links desconhecidos, encurtados ou recebidos por mensagens não solicitadas, mesmo quando aparentarem urgência.
- *Arquivos e downloads:* Não abrir anexos, executáveis, planilhas com macros ou pacotes de procedência duvidosa.
- *Higiene contínua:* Manter sistema operacional, navegadores e antivírus sempre atualizados, além de usar autenticação multifator e gerenciador de senhas.
-
