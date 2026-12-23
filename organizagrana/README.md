# OrganizaGrana

App de finanças pessoais para iniciantes: ganhos e gastos, dívidas e meta de reserva, em português simples. Funciona como site instalável (PWA) no Android e no iPhone, sem loja de aplicativos.

## Estado atual

Versão de teste com login local e trava de 2 aparelhos por conta, para validar o fluxo com o dono do produto.

## Para vender de verdade

1. Ligar o login a um servidor com banco de dados (ex.: Supabase Auth + Postgres), para a conta e os dados acompanharem o comprador em qualquer aparelho.
2. Liberar acesso somente após confirmação de pagamento (webhook da Hotmart/Kiwify/Mercado Pago marcando a conta como paga).
3. Manter a trava de aparelhos no servidor: registrar os aparelhos da conta e bloquear o terceiro.
4. Publicar em domínio próprio com HTTPS.
5. Política de privacidade e termos, por tratar de dados financeiros (LGPD).

Sem o servidor, o login local não impede compartilhamento real: quem tiver o link pode criar a própria conta no próprio aparelho.
