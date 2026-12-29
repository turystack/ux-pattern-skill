# Autenticação

> **Contexto necessário**: métodos aceitos (senha, código por e-mail/SMS, provedores sociais), se o produto tem cadastro aberto, se há várias contas/contextos por pessoa, de onde a pessoa vem e para onde volta.

A tela de entrada tem um único trabalho: deixar a pessoa entrar com o menor número de decisões. Ela não tem casca, nem navegação, nem distração.

**Onde ela mora.** Na web, as telas de entrada, cadastro, código e recuperação existem **só em `apps/auth`**, sobre OAuth PKCE. Um app web de produto nunca desenha formulário de login: sem sessão, ele manda a pessoa para `apps/auth` com o caminho de volta e o motivo, e ela volta para onde ia (`PRM-3`, `RTE-7`). O app nativo é outro caso: tem as próprias telas de entrada e não usa a web (ver "Mobile"). A autenticação web é superfície pública, portanto responsiva e mobile-first (`RSP-1`).

## Anatomia (web)

1. Logo no canto superior esquerdo (não centralizado sobre o formulário).
2. Coluna estreita centralizada (~320–360 px) — o arranjo padrão; o produto pode trocá-lo pelo painel de marca ao lado (ver "Regras"): título ("Acessar conta"), subtítulo de uma linha. **A tela cabe inteira sem rolar** no desktop (a partir de 1280×720): ritmo vertical compacto, rodapé (idioma, copyright) sem empurrar o conteúdo, alertas e provedores compactos. No celular só rola o que não cabe de verdade (formulário longo com teclado aberto).
3. **Erro do formulário** ("Credenciais inválidas"), quando houver, **acima dos campos** (`FRM-9`), com a frase do dicionário para o código (`FRM-11`, `ERR-9`).
4. Campos com rótulo; senha com botão de mostrar (com nome acessível); **senha nova com o medidor de força no lugar do texto de regras** (D14 em `00-foundations.md`). Cada campo pede o teclado e o preenchimento automático certos (e-mail, senha atual, código de uso único — `FRM-14`).
5. "Esqueci minha senha" alinhado à direita, **logo abaixo do campo de senha**.
6. Botão principal de largura total ("Entrar").
7. Divisor "ou" e provedores alternativos em botões de contorno, com o ícone do provedor.
8. Rodapé do bloco: "Ainda não tem conta? **Criar conta**".
9. Rodapé da página: seletor de idioma à esquerda, copyright à direita.

## Regras

- **O app é privado ou público, decidido na criação.** Privado: sem sessão não há tela nenhuma. Público: há telas abertas sem login, e a entrada só aparece na área que pede sessão ou na ação que precisa de uma pessoa (`RTE-7`).
- **Produto web redireciona, não desenha login.** Sem sessão, a rota protegida leva a `apps/auth` com o caminho de volta (caminho + busca, do mesmo app) e o motivo; depois de entrar, a pessoa cai exatamente onde ia (`PRM-3`, `RTE-7`).
- **Cadastro progressivo.** Peça só o e-mail (ou telefone) no primeiro passo e mande o código; senha e dados vêm depois. Uma parede de campos espanta.
- **Código de verificação em caixas individuais** (`OTPInput`, 6 caixas), teclado numérico e preenchimento automático do código no celular (`FRM-14`), contador de reenvio visível ("Reenviar código em 00:50") e "Cancelar" como saída. Enquanto o contador corre, "Reenviar" fica inerte com o motivo (o próprio contador). O contador é um só: o hook `useResendCountdown` do `packages/web-ui` (começa cheio quando o passo do código monta, recomeça a cada reenvio que saiu), usado por toda tela que recebe código — entrar com código, redefinir senha e aceitar convite no `apps/auth`, e o diálogo `ApplicationCodeVerification` do console e do backoffice; nenhuma tela conta o tempo por conta própria. Gate: "the resend countdown on every code-entry surface", em `web-laws.test.ts` da CLI.
- **Diga para onde o código foi** ("Digite o código de 6 dígitos enviado para rafa@example.com"). O destino na tela confirma que o código foi para o lugar certo.
- **Erro de campo embaixo do campo; erro de credencial acima do formulário** (`FRM-9`), sem dizer qual dos dois errou.
- **Conteúdo protegido explica o porquê.** Quem abre um link protegido sem sessão chega à autenticação com o motivo à esquerda ("Faça seu login para ver @perfil", com o @ destacado) e o login à direita. Depois de entrar, a pessoa volta para onde ia.
- **Várias contas ou contextos:** depois do login, uma tela "Em qual perfil você quer entrar?" com cartões (avatar, nome, "…"), um "+" para adicionar e "Sair". Diga que dá para trocar depois (no produto, pelo `ScopeSwitcher`).
- **Arranjo: coluna centralizada por padrão; painel de marca ao lado, se o produto escolher.** O padrão é a coluna estreita sozinha no meio. Um produto pode escolher, por cliente, o formulário ao lado de um painel de marca, **só a partir de `lg`**: o painel é o lado direito da página (formulário 60%, painel 40%) e **ocupa a altura inteira da tela, de cima a baixo**, nunca uma faixa do tamanho do texto; **cabeçalho e rodapé ficam só sobre a coluna do formulário**, sem atravessar o painel. **Abaixo de `lg` (tablet e celular) o painel não aparece**: a página é só a coluna centralizada, sem empilhar (`RSP-1`, `RSP-2`). O formulário continua na mesma coluna estreita. O painel leva **só a marca** — uma linha de boas-vindas e uma frase curta, sobre o gradiente do tema — **sem ação, sem link e sem nada do formulário** (título, campos, erros e provedores ficam na coluna). Abaixo de `lg`, cabeçalho e rodapé voltam à largura toda, e **a página continua cabendo inteira em 1280×720, sem rolar**. Carregando ou com erro da transação, a página fica centralizada.
- **Admin entra pelo mínimo:** logo, título, e-mail, senha, "Entrar". Sem cadastro, sem provedores sociais.
- **O cliente que pediu a entrada decide o cadastro.** "Criar conta" só aparece quando o cliente OAuth abre cadastro (`opensSignUp` do registro de clientes: só o de organizações de cliente, o console). Aberta a partir do backoffice, a entrada não oferece cadastro, a rota `/sign-up` volta para a entrada e o servidor recusa a conta (`iam.sign_up_closed`). Quem não é operador é recusado na entrada do backoffice (`iam.operator_required`), com a frase do dicionário acima do formulário — nunca uma sessão sem permissão Um convite também só é aceito pelo console (`iam.organization_outside_client`) (`IAM-26`, `IAM-27`, `IAM-28` em `turystack-modeling-pattern`).
- **Provedor não configurado no ambiente não aparece.** É a exceção declarada à regra de "indisponível fica inerte com motivo" (`ARC-ERR-9`): um provedor que o ambiente não ligou não é uma capacidade bloqueada para a pessoa, é algo que esta implantação não oferece. Nenhuma linha de configuração aparece para quem usa.

## Estados

Validação de campo · credencial inválida (acima do formulário) · código expirado (com "Reenviar") · conta bloqueada (com contato) · **muitas tentativas** (429, código `rate_limit.exceeded`: a frase do dicionário, nada reenviado sozinho) · sem rede (o botão fica inerte com "Sem conexão" e os dados digitados ficam, `UST-12`).

## Recuse

- Formulário de login dentro de um app de produto ou dentro do app nativo.
- Texto de configuração vazando para a tela ("Defina VITE_…").
- Imagem de fundo ocupando metade do login de um app de trabalho. A imagem cheia é do onboarding do app nativo, não de cada login. O painel de marca é gradiente do tema com texto, não foto.
- Botão, link, campo ou alerta dentro do painel de marca; o painel no tablet ou no celular; o painel como faixa que não vai de cima a baixo da tela; cabeçalho ou rodapé atravessando o painel.
- Cadastro escondido só na tela: o link some, mas a rota ou a API ainda abrem conta pelo backoffice.
- Dizer qual credencial está errada ("e-mail não cadastrado") no login.
- Confirmar senha em campo duplicado quando existe "mostrar senha".
- Erro de credencial escrito na tela em vez da frase do dicionário.

## Mobile

**O app nativo tem as próprias telas de entrada** (`RTE-7`). Ele fala direto com a API: nada de navegador, redirecionamento ou `apps/auth`. O fluxo é este:

1. **Onboarding** no primeiro uso: um carrossel nosso, em tela cheia. Cada slide tem imagem, vídeo ou GIF, título e uma linha. Pontos mostram a posição. O carrossel avança sozinho e aceita o gesto.
2. **"Entrar" no último slide**, primário, largura total. Se o produto tem cadastro aberto, "Criar conta" vem logo abaixo, secundário. Sem cadastro, só "Entrar".
3. **O botão abre a entrada do app**, com os componentes do sistema: um passo por tela, as mesmas formas de entrar, regras e frases da web. Código e recuperação de senha também são telas do app. Apple e Google usam a folha do próprio sistema.
4. **Voltar cancela.** Do primeiro passo, a pessoa volta ao último slide, sem erro.
5. **Um deep link que chegou sem sessão** abre depois da entrada.
6. **App público** (aberto mesmo sem login) começa na primeira tela aberta, não na entrada. O pedido para entrar aparece quando a ação precisa de uma pessoa, diz o motivo e, depois, volta à mesma ação.

- O que pede sessão mora no **Perfil**, depois da entrada: alterar senha, verificação em duas etapas, dispositivos conectados, sair (`settings-security` em `13-mobile.md`).
- Botões de largura total; o primário em contraste máximo (fundo claro em tema escuro).
- iOS: botão voltar do sistema, título centralizado. Android: seta do sistema, título centralizado.

Os prints mobile de login, validação, credencial errada, cadastro por e-mail e código são a referência das telas nativas. Como na web, "Esqueci minha senha" fica colado no campo de senha e o erro de credencial fica acima do formulário.

## Exemplos

Anatomia completa: rótulo acima do campo, placeholder com o formato (`FRM-12`, `ACC-3`), "Esqueci minha senha" colado na senha.

![web/auth-login](examples/web/auth-login.webp)

Só e-mail + "Continuar".

![web/auth-signup-progressive](examples/web/auth-signup-progressive.webp)

Um campo, um botão, voltar.

![web/auth-forgot](examples/web/auth-forgot.webp)

Conteúdo protegido com motivo.

![web/auth-gate-contextual](examples/web/auth-gate-contextual.webp)

Escolher perfil depois do login.

![web/auth-choose-context](examples/web/auth-choose-context.webp)

Login administrativo.

![admin/auth-login-minimal](examples/admin/auth-login-minimal.webp)

Último slide do onboarding: imagem cheia, título, uma linha, pontos de posição, "Entrar" e, com cadastro aberto, "Criar conta".

![iOS · auth-welcome](examples/mobile/ios/auth-welcome.webp) ![Android · auth-welcome](examples/mobile/android/auth-welcome.webp)

Tela nativa de login.

![iOS · auth-login](examples/mobile/ios/auth-login.webp) ![Android · auth-login](examples/mobile/android/auth-login.webp)

Tela nativa: validação de campo.

![iOS · auth-login-validation](examples/mobile/ios/auth-login-validation.webp) ![Android · auth-login-validation](examples/mobile/android/auth-login-validation.webp)

Tela nativa: credencial errada, com o erro acima do formulário, como na web.

![iOS · auth-login-wrong-credentials](examples/mobile/ios/auth-login-wrong-credentials.webp) ![Android · auth-login-wrong-credentials](examples/mobile/android/auth-login-wrong-credentials.webp)

Tela nativa: cadastro só com e-mail.

![iOS · auth-signup-email](examples/mobile/ios/auth-signup-email.webp) ![Android · auth-signup-email](examples/mobile/android/auth-signup-email.webp)

Tela nativa: código, com o destino na frase, seis caixas, contador de reenvio, "Cancelar" e teclado numérico.

![iOS · auth-otp-code](examples/mobile/ios/auth-otp-code.webp) ![Android · auth-otp-code](examples/mobile/android/auth-otp-code.webp)

## Antes de terminar

- [ ] Nenhum app de produto e nenhum app nativo desenha formulário de login; o produto redireciona com caminho de volta e motivo.
- [ ] Existe um único botão preenchido em cada tela do fluxo.
- [ ] Nenhuma tela do fluxo rola em 1280×720 ou maior.
- [ ] Se o produto escolheu o painel de marca: ele aparece só a partir de `lg`, como lado direito da página, de cima a baixo da tela, com cabeçalho e rodapé só sobre a coluna do formulário; abaixo de `lg` a página é só a coluna centralizada; e ele só tem boas-vindas e uma frase — nada clicável, nada do formulário.
- [ ] "Esqueci minha senha" está colado no campo de senha.
- [ ] O erro de credencial fica acima do formulário, vem do dicionário e não revela qual campo errou.
- [ ] O código diz o destino e tem contador de reenvio e saída.
- [ ] No app nativo, o onboarding termina em "Entrar" (e "Criar conta", se houver cadastro), que abre as telas de entrada do próprio app; voltar leva ao último slide.
- [ ] O app é privado ou público, e no público a entrada só aparece quando a ação precisa de uma pessoa, com o motivo e a volta à mesma ação.
- [ ] Nenhuma string técnica aparece para quem usa.
