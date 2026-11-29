# Garimpo do Vinho: pendências para quando valer a pena

- [ ] **Publicar pela API oficial do Instagram (grátis, sem o limite de 20/mês do Metricool)**
  - Quando: conta com ~300–500 seguidores ou cota do Metricool virando gargalo.
  - Dono: criar app na Meta for Developers (Instagram API com login do Instagram), ~15 min.
  - Claude: guardar o token no Supabase (privado), publicar via pg_net/Edge Function, renovar token a cada 60 dias, voltar com stories diários.
- [ ] Destaques no perfil (manual no app): Ofertas, Uvas, Dicas, Achados.
- [ ] Novas lojas parceiras (Awin e outros programas) quando houver aprovações.

## Amazon: preço automático pela Creators API (quando valer)
- Hoje (29/11) a Amazon bloqueia a leitura automática das páginas; o site mostra uma vitrine SEM preço ("Ver preço na Amazon").
- A Creators API (substituta da PA-API) libera preço e estoque oficialmente, mas exige: conta de Associados com aprovação final e pelo menos 10 vendas qualificadas nos últimos 30 dias.
- Quando bater isso: o dono gera as credenciais em Associados > Ferramentas > Creators API e chama o Claude para ligar o preço automático.
