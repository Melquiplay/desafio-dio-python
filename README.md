# Simulação Educacional de Ameaças em Python (Visão Defensiva)

> Aviso de Segurança e Escopo: Este repositório tem finalidade estritamente educacional. Os estudos foram conduzidos em ambiente local isolado e controlado, utilizando apenas arquivos fictícios de laboratório. Por questões de segurança e risco de má interpretação dos mecanismos da plataforma, scripts operacionais completos, rotinas de evasão/furtividade, chaves e mecanismos de exfiltração não foram publicados.

## Objetivo do Desafio
Registrar a prática e o entendimento conceitual dos cenários de ransomware e keylogger em laboratório, evidenciando o fluxo de testes realizados (incluindo criação de arquivos de teste, cifragem e restauração) com foco em detecção, mitigação, recuperação e conscientização.

## 1. Ransomware Simulado (Fluxo Prático e Restauração)
- *Preparação do ambiente:* Em um diretório isolado no editor de código, foram criados arquivos fictícios de exemplo para simular dados de teste (sem informações reais ou sensíveis).
- *Execução do ciclo de bloqueio:* Foi executada uma rotina local de criptografia simétrica sobre os arquivos de teste, alterando o conteúdo para um formato ilegível e gerando um aviso simulado de recuperação/resgate no próprio diretório.
- *Validação da restauração:* Em seguida, foi executada a etapa inversa utilizando a chave gerada no laboratório, confirmando que os arquivos voltaram ao estado original e legível sem perda de dados no cenário controlado.
- *O que não está no repositório:* O código-fonte completo, a chave de laboratório e os arquivos cifrados foram omitidos para evitar publicação de artefatos de alto risco.

## 2. Keylogger Simulado (Análise Conceitual e Defensiva)
- *Escopo:* Tratado em nível arquitetural e defensivo, sem publicar código de captura de teclas, mecanismos de ocultação de janela ou rotinas de envio automático por e-mail.
- *Dinâmica observada em laboratório:* O estudo abordou como ouvintes de eventos de entrada registram caracteres e teclas especiais em log local, além de como o comportamento muda quando há tentativa de persistência ou saída de dados pela rede.
- *Detecção e controles:* Monitoramento comportamental por EDR/antivírus, privilégio mínimo, controle de execução de scripts não assinados, MFA resistente a phishing e alertas para conexões de saída inesperadas.

## 3. Medidas de Defesa e Mitigação
- *Antivírus e EDR:* Manter proteção em tempo real ativa, com detecção comportamental, bloqueio de alterações em massa de arquivos e proteção de pastas críticas.
- *Firewall e segmentação:* Restringir conexões externas não autorizadas e isolar ambientes de teste em redes controladas ou sandboxes.
- *Backups e recuperação:* Manter cópias offline ou imutáveis e testar a restauração periodicamente para reduzir o impacto de incidentes.

## 4. Reflexão e Conscientização do Usuário
- *Links e mensagens:* Evitar clicar em links desconhecidos, encurtados ou recebidos por mensagens não solicitadas, mesmo quando aparentarem urgência.
- *Arquivos e downloads:* Não abrir anexos, executáveis, planilhas com macros ou pacotes de procedência duvidosa.
- *Higiene contínua:* Manter sistema operacional, navegadores e antivírus sempre atualizados, além de usar autenticação multifator e gerenciador de senhas.
