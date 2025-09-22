Casa Gaúcha - Next.js (minimal) project
=======================================

Conteúdo:
- app/layout.js
- app/cartas/page.js
- app/desagios/page.js
- app/globals.css

Como publicar na Vercel (resumo):
1. Crie conta em https://vercel.com e faça login.
2. Na Dashboard -> New Project -> Import (upload .zip) ou conectar GitHub.
3. Se subir o .zip, a Vercel instalará dependências automaticamente e fará deploy.
4. Conecte seu domínio (www.casagauchaconsorcios.com.br) nas configurações do projeto.

Observações:
- Este pacote é intencionalmente leve (sem node_modules).
- URLs de integração já apontam para:
    - https://fragaebitelloconsorcios.com.br/api/json/contemplados
    - https://fragaebitelloconsorcios.com.br/api/json/desagios
- As páginas são carregadas via fetch no cliente (atualizam em tempo real quando o parceiro atualiza o JSON).

Boa implantação! Se quiser, eu posso gerar também a versão com Git (commits) ou ajustar estilos.
