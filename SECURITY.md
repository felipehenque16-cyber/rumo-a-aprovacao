# Segurança — Rumo à Aprovação

## Arquitetura observada
Este repositório contém uma aplicação estática (HTML, CSS e JavaScript), sem API própria, serviço de autenticação, banco de dados, processamento de pagamentos ou upload de documentos no servidor. O progresso é salvo no `localStorage` do navegador. Não inserir credenciais, dados pessoais sensíveis ou segredos nesse armazenamento.

## Proteções adicionadas
- CSP e cabeçalhos HTTP no deploy Vercel: HSTS, anti-clickjacking, proteção contra MIME sniffing, política de referência e permissões do navegador.
- Scripts inline de inicialização movidos para arquivos locais, permitindo CSP sem `unsafe-inline` em `script-src`.
- Importação de progresso limitada a 2 MB e validada por tipo, tamanho, enumeração, IDs, datas, horários, durações, respostas e estruturas aninhadas antes de persistir/renderizar.
- Não há manifesto npm/package-lock; Chart.js foi atualizado de 4.4.1 para 4.6.2. Lucide permanece fixado em 0.469.0 para evitar uma mudança de versão principal sem teste visual completo; não foi localizada uma advisory publicada para Chart.js ou Lucide nas páginas de segurança consultadas.

## Itens que exigem backend
Autenticação, hash de senhas, links de redefinição expirantes, autorização administrativa, sessões/cookies `HttpOnly; Secure; SameSite`, rate limiting, CSRF em endpoints mutáveis, validação server-side, uploads seguros, consultas parametrizadas, regras de preço/pagamento e logs de auditoria não podem ser implementados com segurança apenas no cliente. Se esses recursos forem adicionados, devem existir em API/backend com banco privado, autorização por padrão, validação de entrada, limitação de requisições e logs sem segredos.

## Operação
- Ativar Secret Scanning e Push Protection nas configurações de segurança do GitHub, se disponíveis.
- Revisar periodicamente dependências e URLs/CDNs; preferir versões fixas e SRI com hashes oficiais.
- Confirmar que o domínio de produção usa HTTPS e que os cabeçalhos estão ativos no host efetivo. `vercel.json` só é aplicado em deploy Vercel.
- O progresso local é editável pelo usuário/dispositivo e não deve ser tratado como registro confiável para decisões administrativas ou financeiras.
