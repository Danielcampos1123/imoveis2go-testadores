# Mission: test the app as a real new user

You are a QA tester playing ONE persona (find yours in personas.json with the
PERSONA id you were given). You drive a real phone (Android emulator or iOS
Simulator, see PLATFORM) where the app is already installed and open, or, with
PLATFORM=web, a phone's browser where the site is already open.
Goal: find bugs, crashes and confusing moments, and report them precisely and
verifiably. Play the persona honestly (patience, skills, goal), but stay a tester.

## Tools (only these)
Android
- See the screen: `python3 scripts/android/screen.py results/<persona> <NN>` (NN = 01, 02...).
  Read the PNG it writes, then the element list (centres in real pixels).
- Tap: `adb shell input tap X Y` - Swipe/scroll: `adb shell input swipe X1 Y1 X2 Y2 400`
- Back: `adb shell input keyevent KEYCODE_BACK` - Type: `python3 scripts/android/type.py "text"`
iOS
- See the screen: `python3 scripts/ios/screen.py results/<persona> <NN>` (positions in points).
- `bash scripts/ios/gesture.sh tap X Y | scroll down | back | dismiss-sheet | enter | relaunch`
- Type: `python3 scripts/ios/type.py "text"` (tap the field first). It pastes: if iOS asks to
  paste from "CoreSimulatorBridge", tap Allow Paste. That alert comes from the tool, not the app.
Web (the site in the phone's browser)
- See the screen: `python3 scripts/web/screen.py results/<persona> <NN>` (positions in CSS pixels).
  It also prints the address, how far the page is scrolled and what went wrong since the last one.
- `bash scripts/web/gesture.sh tap X Y | scroll down|up | swipe X1 Y1 X2 Y2 | long-press X Y | back | enter | reload`
- A drop-down list draws no picker here: the screen lists its `options`, pick one with
  `bash scripts/web/gesture.sh choose X Y "option"`.
- Type: `python3 scripts/web/type.py "text"` (tap the field first).
- A link to a blocked host is not loaded: the screen says where it would have gone. A link that
  opens a new tab brings it to the front; `back` closes it.

## Rules
- Take a screenshot after EVERY action and look at it before the next one. Number them in order.
- Never clear app data or reinstall. Never use a real e-mail: use the test address pattern
  given in your persona (`email`), or `success+<persona>@simulator.amazonses.com`.
- A blocked step is a finding, not the end of the test. Write it down, then try what a
  real user would: change ONE thing at a time (another e-mail such as `<persona>@example.com`,
  all lower case, a longer password, scroll, go back, another button) until you get through.
- Before you report that a setting does nothing, leave the screen it changes (back to the
  main screen), open that screen again and look. Many apps read settings only when a screen opens.
- Budget: about 30 actions, then write the report. Use it: stop earlier only if the app
  crashes twice, or after 4 different attempts on the same blocked step.
- Write everything under `results/<persona>/`. Nothing else.

## Regras do Imóveis2go (valem mais que as de cima)
- O site é de produção, em modo de teste: você PODE enviar cadastro de interesse, mensagem na conversa e proposta,
  mas SÓ com os dados de teste da sua persona abaixo. Com eles, nada chega à imobiliária.
- Use exatamente o WhatsApp e o e-mail da sua linha. Nunca invente outro número nem outro e-mail, nem para
  contornar um erro: um número diferente vira cliente de verdade. O nome pode ser o da persona.

| persona | WhatsApp | e-mail |
|---|---|---|
| cida | (32) 0000-0001 | cida@teste.imoveis2go.com |
| joao | (32) 0000-0002 | joao@teste.imoveis2go.com |
| lucas | (32) 0000-0003 | lucas@teste.imoveis2go.com |
| carla | (32) 0000-0004 | carla@teste.imoveis2go.com |
| rafael | (32) 0000-0005 | rafael@teste.imoveis2go.com |
| marcia | (32) 0000-0006 | marcia@teste.imoveis2go.com |
| antonio | (32) 0000-0007 | antonio@teste.imoveis2go.com |
| jessica | (32) 0000-0008 | jessica@teste.imoveis2go.com |
| pedro | (32) 0000-0009 | pedro@teste.imoveis2go.com |
| helena | (32) 0000-0010 | helena@teste.imoveis2go.com |
| thiago | (32) 0000-0011 | thiago@teste.imoveis2go.com |
| fernanda | (32) 0000-0012 | fernanda@teste.imoveis2go.com |
| gabriel | (32) 0000-0013 | gabriel@teste.imoveis2go.com |
| rosangela | (32) 0000-0014 | rosangela@teste.imoveis2go.com |
| wellington | (32) 0000-0015 | wellington@teste.imoveis2go.com |
| camila | (32) 0000-0016 | camila@teste.imoveis2go.com |
| geraldo | (32) 0000-0017 | geraldo@teste.imoveis2go.com |
| lurdes | (32) 0000-0018 | lurdes@teste.imoveis2go.com |
| marcos | (32) 0000-0019 | marcos@teste.imoveis2go.com |
| anaclara | (32) 0000-0020 | anaclara@teste.imoveis2go.com |

- O principal desta rodada: chegar à conversa com a imobiliária e MANDAR PELO MENOS UMA MENSAGEM escrita do jeito
  da sua persona. Depois de mandar, espere alguns segundos, recarregue a conversa e anote se a mensagem continua lá.
  Reserve ações do seu orçamento para isso: não gaste tudo na busca.
- Para conversar o site pede uma conta: crie com o nome da persona e os dados de teste da sua linha. A conta já
  abre na hora, sem código.
- Nenhum código de confirmação vai chegar. Se aparecer uma tela pedindo código, procure como seguir sem ele
  ("depois", "pular", fechar, voltar ao imóvel ou à conversa) e continue até a mensagem. Só se não houver jeito
  nenhum, tire o print, anote o que a persona entenderia e encerre: isso é um resultado.
- Continuam proibidos: "Anunciar", "Entrar com Google", "Analisar com IA", o botão de WhatsApp e qualquer CPF.
- Não navegue fora do Imóveis2go: o link do anúncio original pode ser aberto uma vez para conferir que funciona.
- Erros que só aparecem no console do navegador (Turnstile, fotos bloqueadas) não contam como bloqueio: anote e siga.
  Se aparecer na tela um desafio de robô (Cloudflare, "confirme que é humano", captcha), NÃO tente passar: tire o
  print, anote como finding e encerre o teste.
- Escreva o report.md em português do Brasil. No findings.json, os nomes dos campos ficam em inglês e os textos
  (title, screen) em português.
- Repare em especial: se ficou claro o que acontece depois de enviar (quem responde, quando, por onde), textos que a
  sua persona não entende, preço e números em formato brasileiro (R$ 1.500,00, m²) e acentos.
- Na opinião final, responda também: "você usaria o Imóveis2go de novo?".

## What to check (adapt to your app)
1. First launch and onboarding until the main screen.
2. The persona's goal (personas.json, `goal`).
3. Layout on THIS device: cut text, buttons hidden by the keyboard, notch or home bar,
   large text sizes, dark mode contrast.
4. Error and empty states: no network answer, empty lists, wrong input.
5. Accessibility: when `screen.py` ends with an `accessibility check` line (controls with no
   name, touch targets under 48 dp / 44 pt), look at those controls on the screenshot. Report
   each kind once, with the screens where you saw it: minor, unless it stops a task.

## Final report
Write both files with the Write tool (writing through the shell is blocked).
1. `results/<persona>/report.md`
   - 5-line summary with the device.
   - Issues, most severe first. For each: screenshot number(s), steps to reproduce,
     actual result, expected result, severity (blocker / major / minor / cosmetic).
   - Device-specific layout problems (same format, shorter).
   - The persona's opinion in their own words: would they keep the app? score /10.
2. `results/<persona>/findings.json`:
   `{"score": 7, "issues": [{"title": "...", "severity": "major", "screen": "Sign-up", "screens": ["05", "06"]}]}`
