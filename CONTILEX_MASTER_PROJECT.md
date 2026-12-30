# CONTILEX — MASTER PROJECT & CONTINUITY LOG

> Documento de continuidade do projeto. Atualizar ao final de cada sessão e antes de qualquer mudança relevante em produção.
> **Regra:** este documento registra o histórico conhecido; não substitui a validação do estado atual do GitHub, Cloudflare ou ferramentas de analytics.

## 1. Identificação

- Projeto: Contilex Condomínios
- Site: https://www.contilexcondominios.com.br/
- Repositório: https://github.com/fabioanjos91/contilex-condominios
- Repositório completo: `fabioanjos91/contilex-condominios`
- Objetivo: manter e evoluir o site institucional da Contilex, com foco em síndico profissional e administração condominial em Londrina–PR, SEO local, geração de contatos e mensuração.

## 2. Protocolo de segurança e continuidade

1. Antes de alterar código, identificar branch, último commit, PRs abertos/fechados e estado do deploy.
2. Não fazer merge, deploy ou alteração de produção sem verificar o diff, os checks e o impacto.
3. Distinguir sempre: **preparado**, **em PR**, **integrado**, **publicado** e **validado em produção**.
4. Não declarar uma correção concluída sem evidência verificável.
5. Preservar auditorias, resultados, URLs, datas, commits, PRs e evidências. Não reconstruir dados ausentes por suposição.
6. Ao encerrar cada sessão, atualizar este documento com data, trabalho realizado, evidências, pendências e próxima ação.
7. Se houver conflito entre este documento e o estado real do repositório/produção, prevalece o estado verificado; registrar a divergência aqui.

## 3. Histórico recuperado — sujeito a reconfirmação

As informações abaixo foram recuperadas do histórico de trabalho em conversas anteriores. Devem ser conferidas no GitHub e na produção antes de serem tratadas como estado atual.

### Auditoria e correções anteriores
- Auditoria inicial do site registrada como concluída.
- Correção de canonical na página de solicitação de proposta registrada.
- Correção de link/âncora relacionado a “Síndico Profissional” registrada.
- PR #1 registrado como integrado.
- PR #2, relacionado a textos de links, registrado como preparado/pendente de integração na última anotação recuperada.
- Uma instalação de GA4 com ID `G-R2W04C1RNV` foi registrada em 13 páginas; confirmar se permanece ativa e se os eventos estão chegando.
- Integração/configuração do Google Search Console foi discutida; confirmar propriedade, sitemap e cobertura de indexação diretamente na conta.

### Desempenho e otimização
- Resultados de auditoria anteriormente registrados: PageSpeed mobile 99; acessibilidade 96; boas práticas 100; SEO 100.
- Em atualização posterior, foi reportado desempenho mobile 100/100, FCP/LCP mobile de 1,5 s, TBT 0 ms e CLS 0,021.
- Otimização de imagens para WebP foi registrada.
- PR #7, branch `perf/google-fonts-nonblocking`, foi registrado como criado para carregamento não bloqueante do Google Fonts.
- A última anotação indicava falhas repetidas na geração da prévia do Cloudflare e que o PR #7 ainda não havia sido integrado. Confirmar o estado atual; não assumir que continua aberto nem fazer merge sem revisão.

## 4. Formulário comercial e qualidade dos leads

Validar o fluxo ponta a ponta:
- Campos obrigatórios e validação de formato de e-mail.
- Validação de telefone brasileiro e tratamento de números incompletos.
- Feedback claro ao usuário quando os dados forem inválidos.
- Proteção contra spam e envios automatizados, se aplicável.
- Destino real do formulário: serviço/API, e-mail, CRM ou outro endpoint.
- Tratamento de falhas de rede/servidor e confirmação de sucesso somente após resposta positiva.
- Testes com dados válidos e inválidos, sem enviar mensagens reais indevidas.
- Documentar o que é validação sintática e o que exige verificação externa. Um formulário não consegue garantir sozinho que uma caixa postal ou número realmente exista.

## 5. SEO, analytics e presença local

Verificar e documentar:
- Google Search Console: propriedade verificada, sitemap, páginas indexadas, erros e ações manuais.
- GA4: tag ativa, eventos principais e conversões de formulário.
- SEO técnico: canonical, robots.txt, sitemap.xml, metadados, links internos e redirecionamentos.
- Dados estruturados Schema.org adequados ao negócio, validados com ferramenta apropriada.
- SEO local para “administradora de condomínios em Londrina” e “síndico profissional em Londrina”.
- Perfil da Empresa no Google: dados, categorias, serviços, fotos, avaliações e consistência NAP.
- Desempenho mobile e Core Web Vitals, registrando URL, data, dispositivo e ferramenta.

## 6. Infraestrutura e publicação

- Cloudflare é a plataforma de publicação/hospedagem mencionada no histórico.
- Confirmar domínio, projeto, branch de produção, último deployment, status e logs.
- Investigar falhas de preview separadamente de falhas de produção.
- Não alterar configurações DNS, secrets, variáveis de ambiente ou regras de cache sem necessidade comprovada e registro da mudança.

## 7. Estado de continuidade

**Última referência histórica recuperada:** 27/12/2026.

**Próxima ação prioritária:** fazer uma leitura somente de diagnóstico do GitHub e Cloudflare:
1. Confirmar branch padrão e último commit.
2. Listar PRs abertos e verificar PRs #1, #2 e #7.
3. Inspecionar o diff e os checks do PR #7 e verificar se a branch ainda existe.
4. Identificar o último deployment de produção e comparar o commit publicado com o branch padrão.
5. Só então retomar a auditoria do formulário e das integrações.

**Não executar merge nem deploy durante essa etapa de diagnóstico.**

## 8. Registro de sessões

### 2026-12-30 — Criação do documento mestre
- Criado este arquivo para centralizar continuidade e evitar perda de contexto entre conversas.
- Conteúdo inicial compilado a partir do histórico disponível; itens históricos marcados para reconfirmação.
- Próxima ação: diagnóstico somente leitura do estado atual do GitHub/Cloudflare e atualização deste documento com evidências atuais.

## 9. Modelo obrigatório para próximas atualizações

Para cada sessão, adicionar uma entrada com:
- Data e responsável:
- Objetivo:
- Estado inicial (branch, commit, PRs/deploys relevantes):
- Ações realizadas:
- Arquivos/URLs/PRs alterados:
- Testes e evidências:
- Resultado: preparado / em PR / integrado / publicado / validado em produção:
- Riscos ou pendências:
- Próxima ação exata:
