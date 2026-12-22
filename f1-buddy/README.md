# Find Your F1 Buddy: protótipo clicável (F1 x PepsiCo Türkiye)

Protótipo mobile-first do conceito 3 do brief: um "fan match" moderado para encontrar companheiros de corrida (por equipa, zona da bancada, dias e interesses). **Não é uma app de encontros.** Tudo é dado fictício: nomes inventados (nome + inicial), avatares de capacete em emoji, sem fotos reais e sem logótipos PepsiCo/F1.

Um só ficheiro: `index.html` (HTML + CSS + JS, sem dependências, funciona offline). Abrir no telemóvel ou no browser.

## O fluxo da demo (≈2 minutos para apresentar)

1. **Entrada**: proposta de valor, nota "não é dating, só 18+", link para a vista de moderador.
2. **Login rápido**: número de telemóvel + código SMS (qualquer código de 4 dígitos), confirmação 18+ e Fan Code.
3. **Quiz de 6 perguntas**: equipa, tipo de fã, dias + zona da bancada, o que procura (ver a corrida, ir a pé desde Beaport, jogos na Fan Village, sair à noite), interesses + línguas, alcunha + avatar.
4. **Fan card**: o que os outros fãs veem (sem apelido nem número).
5. **Buddies**: fãs ordenados por % de afinidade, com os pontos em comum destacados. Passar ou enviar pedido. O pedido é aceite ao fim de ~2 s → ecrã "It's a buddy match!".
6. **Chat moderado**: respostas automáticas do outro fã, sugestão de ponto de encontro oficial. **Para mostrar o filtro:** escrever um número de telefone, link, @handle ou insulto → a mensagem é bloqueada e aparece na vista de moderador.
6b. **Factos F1 quando a conversa para** (pedido do cliente, 22 dez.): depois de 12 s sem mensagens num chat aceite (buddy ou crew), aparece um cartão "Pit-wall fact" com um facto ou um mini-quiz sobre F1 e Istanbul Park. Ao responder, o buddy reage. Botão "🎲 F1 fact" para pedir um à mão. No máximo dois seguidos. Na versão real o intervalo seria ~2 min. Os 13 factos (EN/TR) estão em `FACTS`, verificados em dez. 2026 (Wikipedia, formula1.com, FIA, Motorsport.com, ESPN), sem marcas de bebidas ou snacks.
6b. **Factos F1 quando a conversa para** (pedido do cliente, 22 dez.): depois de 12 s sem mensagens num chat aceite (buddy ou crew), aparece um cartão "Pit-wall fact" com um facto ou um mini-quiz sobre F1 e Istanbul Park. Ao responder, o buddy reage. Botão "🎲 F1 fact" para pedir um à mão. No máximo dois seguidos. Na versão real o intervalo seria ~2 min. Os 13 factos (EN/TR) estão em `FACTS`, verificados em dez. 2026 (Wikipedia, formula1.com, FIA, Motorsport.com, ESPN), sem marcas de bebidas ou snacks.
7. **Denunciar** (🚩): motivos, envio, o fã fica bloqueado.
8. **Crews** (grupos de 4–6): entrar desbloqueia o ponto de encontro (mapa esquemático, Sting lounge / Fan Village), check-in no local (+50 pontos), desafios de grupo e prémio de grupo, chat de grupo.
9. **Me**: fan card, garantias de privacidade (dados apagados 30 dias após a corrida), apagar dados, recomeçar.
10. **Moderator view**: números do evento (fictícios), fila de revisão com mensagens bloqueadas e denúncias, incluindo as geradas durante a demo.

Toggle **EN/TR** em todos os ecrãs (deteta turco pela língua do telemóvel). As traduções turcas foram escritas por mim e devem ser revistas por um nativo antes de ir ao cliente.

## O que editar

Tudo no topo do `<script>`: `TEAMS`, `DAYS`, `AREAS` (zonas da bancada, são exemplos, não a planta real de Istanbul Park), `WANTS`, `INTERESTS`, `FANS` (perfis fictícios), `CREWS` (pontos de encontro), `BLOCK_WORDS`, e os textos em `T.en` / `T.tr`. A afinidade é calculada em `scoreFan()`.

## Limites do protótipo

- Sem backend: nada é guardado nem enviado; recarregar a página recomeça a demo.
- O SMS, as aceitações e as respostas no chat são simuladas.
- Na versão real (Rota A da resposta ao brief): login por SMS, matching no servidor, chat com Stream ou Sendbird (moderação de texto e imagem), moderadores humanos nos dias do evento, apagar dados 30 dias depois.

`screenshots/` tem as capturas em ecrã de telemóvel (390×844).
