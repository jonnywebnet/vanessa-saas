# Vanessa Rangel — Especificação do MVP

**Status:** aprovado para implementação inicial  
**Produto:** plataforma privada de ensino de Pilates e fisioterapia  
**Marca:** Vanessa Rangel  
**Repositório:** `jonnywebnet/vanessa-saas`

## 1. Objetivo

Criar uma plataforma premium de curso único, com módulos e aulas de Pilates e fisioterapia. O MVP deve demonstrar a experiência completa de visitante, aluno e administradora, usando conteúdo fictício e ícones no lugar de mídias reais.

A plataforma não será um marketplace de cursos. O acesso será restrito a pessoas aprovadas pela administração. Pagamento integrado e hospedagem definitiva de vídeos ficam fora desta primeira etapa, mas a arquitetura deve permitir sua inclusão posterior.

## 2. Perfis de usuário

### Visitante

- Visualiza a proposta do curso e a identidade do estúdio.
- Consulta informações resumidas sobre a professora.
- Pode iniciar o fluxo de login/cadastro.
- Não acessa aulas privadas.

### Aluno

- Acessa apenas após aprovação.
- Visualiza dashboard com progresso geral.
- Navega por módulos e aulas.
- Abre o conteúdo demonstrativo da aula.
- Marca aulas como concluídas e pode desfazer a conclusão.
- Visualiza materiais complementares fictícios.
- Recebe certificado demonstrativo quando concluir o curso.
- Pode optar por informar WhatsApp para novidades/notificações.

### Administradora

- Acessa painel separado.
- Visualiza indicadores gerais.
- Gerencia módulos e aulas por CRUD.
- Gerencia alunos e status de aprovação.
- Publica avisos.
- Organiza conteúdo sem editar código.
- Acompanha progresso dos alunos.

## 3. Autenticação e autorização

O MVP deve separar as áreas por papel (`admin` e `student`) e bloquear rotas privadas para visitantes. A interface pode usar uma autenticação demonstrativa local para viabilizar a apresentação sem depender de serviços externos, deixando as interfaces de integração prontas para:

- e-mail e senha;
- login Google;
- recuperação por e-mail;
- recuperação por celular quando houver telefone cadastrado.

Em produção, a sessão deverá ser substituída por autenticação segura no backend Python, com senhas armazenadas usando hash forte, tokens de sessão de curta duração e controle de autorização no servidor.

## 4. Estrutura inicial do curso

Conteúdo fictício para demonstração:

1. **Boas-vindas e fundamentos**
   - Conhecendo o método Pilates
   - Respiração, postura e consciência corporal
   - Como acompanhar sua evolução
2. **Mobilidade e preparação**
   - Mobilidade de coluna
   - Ativação do centro do corpo
   - Alongamento seguro
3. **Fortalecimento e controle**
   - Membros inferiores
   - Estabilidade de ombros
   - Sequência de força funcional
4. **Reabilitação e prática guiada**
   - Princípios de movimento consciente
   - Exercícios de baixo impacto
   - Aula integrada de revisão

Cada aula terá título, descrição, duração fictícia, tipo de mídia, materiais e status de conclusão.

## 5. Páginas do MVP

- Landing page pública premium.
- Login e seleção de perfil demonstrativo.
- Dashboard do aluno.
- Catálogo de módulos e aulas.
- Detalhe da aula.
- Biblioteca de materiais.
- Certificado de conclusão.
- Perfil e preferências de comunicação.
- Dashboard administrativo.
- CRUD de módulos e aulas.
- Gestão de alunos/aprovações.
- Gestão de avisos.

## 6. Direção visual

Paleta inspirada na referência enviada:

- **Preto carvão:** navegação, cabeçalhos e contraste.
- **Bege quente:** superfícies principais e sensação profissional.
- **Rosa queimado/fúcsia controlado:** linhas finas, estados ativos e detalhes de destaque.
- **Off-white:** textos e áreas de respiro.

A estética será minimalista, editorial e premium. Não serão usados gradientes neon, partículas soltas ou animações genéricas. O movimento ficará limitado a transições curtas de interação e estados de navegação. A interface será responsiva, com prioridade para uso em celular.

## 7. Arquitetura prevista

- **Frontend:** React + Vite.
- **Backend:** Python + FastAPI, preparado em estrutura separada.
- **Persistência do MVP:** dados demonstrativos locais para permitir apresentação sem configurar serviços externos.
- **Deploy futuro do frontend:** Vercel.
- **Deploy futuro do backend:** Render, Railway ou serviço gratuito equivalente, conforme disponibilidade e limites vigentes.
- **Banco futuro:** PostgreSQL gerenciado, a escolher entre Supabase, Neon ou Render.
- **Arquivos/vídeos futuros:** armazenamento e streaming privado, preferencialmente serviço com URLs assinadas e expiração.

A decisão de não configurar banco e armazenamento reais nesta etapa é intencional: ainda não há provedor escolhido e o MVP deve permanecer executável sem custo.

## 8. Proteção de conteúdo pago — etapa futura

Vídeos pagos não devem ser tratados como arquivos públicos em `/public` nem como links permanentes. A versão de produção deverá:

1. validar a matrícula e o status do aluno no backend;
2. emitir URL assinada de curta duração;
3. limitar o domínio permitido quando o provedor suportar;
4. evitar exposição de credenciais no frontend;
5. registrar acesso e revogar acesso de alunos bloqueados.

Nenhuma proteção absoluta contra gravação de tela será prometida.

## 9. Fora do escopo do MVP

- Checkout e cobrança.
- Integração real com Google OAuth.
- Envio real de e-mails, SMS ou WhatsApp.
- Upload real de vídeos e imagens.
- Streaming privado.
- Certificado com validade jurídica ou assinatura digital.
- Dados clínicos, prontuários ou anamnese.
- Integração com gateway de pagamento.

## 10. Critérios de aceite

- O visitante consegue entender a proposta e chegar ao login.
- O aluno consegue visualizar módulos, abrir aulas e acompanhar progresso.
- O certificado demonstrativo aparece somente após a conclusão do curso.
- A administradora consegue editar módulos, aulas, alunos e avisos pelo painel.
- As áreas de aluno e administradora são visualmente e funcionalmente separadas.
- A aplicação é responsiva em largura móvel e desktop.
- O projeto possui instruções de execução local e próximos passos de deploy.
- O backend Python possui uma base inicial documentada, mesmo que o modo demonstrativo do frontend ainda utilize dados locais.

## 11. Próximas decisões após o MVP

1. Escolher provedor de autenticação.
2. Escolher PostgreSQL e política de migrações.
3. Definir provedor de vídeo privado.
4. Definir gateway de pagamento.
5. Definir política de aprovação, cancelamento e expiração.
6. Adicionar LGPD, consentimentos e política de privacidade.
7. Substituir dados fictícios por APIs autenticadas.
