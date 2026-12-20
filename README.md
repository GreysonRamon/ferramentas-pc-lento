# Ferramentas gratuitas que realmente funcionam para PC lento

Lista curada da **NeutralNet** (@neutralnet.ia): projetos gratuitos, reais e
verificados para diagnosticar e aliviar um PC ou notebook lento — sem promessa
milagrosa e sem programa duvidoso.

> Antes de tudo: nenhuma ferramenta conserta hardware morrendo. Se o disco
> está falhando, a memória está com erro ou a máquina superaquece, o caminho
> é diagnóstico e reparo. E faça **backup** antes de desinstalar ou apagar
> qualquer coisa.

## As ferramentas recomendadas

### 1. Bulk Crap Uninstaller (BCUninstaller) — desinstalar o que não usa
- **Para que serve:** desinstalar muitos programas de uma vez, incluindo
  aqueles que vieram pré-instalados e você nunca abriu, e limpar sobras.
- **Quando usar:** PC cheio de programa inútil ocupando espaço e iniciando
  junto com o Windows.
- **Licença:** gratuita e de código aberto (Apache 2.0), uso pessoal e
  comercial.
- **Riscos:** desinstalar é definitivo. Confira a lista antes de confirmar e
  não remova drivers nem programas que você não reconhece sem pesquisar.
- **Link oficial:** https://github.com/BCUninstaller/Bulk-Crap-Uninstaller
  (site: https://www.bcuninstaller.com/)

### 2. Autoruns (Microsoft Sysinternals) — controlar o que inicia com o PC
- **Para que serve:** mostrar tudo que inicia automaticamente com o Windows —
  programas, serviços e tarefas — muito além do Gerenciador de Tarefas.
- **Quando usar:** PC demora para ligar e já abre cheio de programa na bandeja.
- **Licença:** gratuita, da própria Microsoft (Sysinternals), portátil
  (não instala nada).
- **Riscos:** desmarcar item do sistema pode impedir algo de funcionar.
  Desative só o que você reconhece (atualizadores, mensageiros, lançadores
  de jogos) e anote o que mudou.
- **Link oficial:** https://learn.microsoft.com/pt-br/sysinternals/downloads/autoruns

### 3. WizTree — descobrir o que está lotando o disco
- **Para que serve:** mostrar em segundos quais pastas e arquivos ocupam mais
  espaço, num mapa visual fácil de entender.
- **Quando usar:** disco quase cheio e o Windows lento por falta de espaço.
- **Licença:** gratuita para uso pessoal; uso comercial pede licença de
  apoiador/empresa.
- **Riscos:** ele só mostra — quem apaga é você. Não apague pastas do Windows
  (como WinSxS) nem arquivos que você não conhece.
- **Link oficial:** https://diskanalyzer.com/

### 4. BleachBit — limpar temporários e cache
- **Para que serve:** apagar arquivos temporários, caches de navegador e logs
  que só ocupam espaço, com pré-visualização antes de excluir.
- **Quando usar:** limpeza periódica e recuperação de alguns GB.
- **Licença:** gratuita e de código aberto (GPLv3), sem anúncios.
- **Riscos:** algumas opções apagam histórico e senhas salvas do navegador.
  Use sempre o botão de pré-visualizar (Preview) e marque só o que entende.
  Baixe só do site oficial — existem cópias falsas.
- **Link oficial:** https://www.bleachbit.org/download

### 5. CrystalDiskInfo — checar a saúde do HD/SSD
- **Para que serve:** ler os dados S.M.A.R.T. do disco e mostrar um veredito
  simples (Bom / Cuidado / Ruim) e a temperatura.
- **Quando usar:** PC travando, congelando por segundos ou demorando para
  abrir qualquer coisa — pode ser o disco morrendo, e aí nenhuma limpeza
  resolve.
- **Licença:** gratuita e de código aberto (MIT).
- **Riscos:** ele diagnostica, não conserta. Se der "Cuidado" ou "Ruim",
  faça backup na hora e planeje a troca do disco.
- **Link oficial:** https://crystalmark.info/en/software/crystaldiskinfo/

## Com cuidado redobrado

### WinUtil (Chris Titus Tech) — ajustes avançados do Windows
- **Para que serve:** painel que reúne instalação de programas, remoção de
  aplicativos pré-instalados, ajustes de privacidade/desempenho e controle
  de atualizações do Windows.
- **Licença:** gratuita e de código aberto (MIT).
- **Por que o cuidado:** ele mexe em registro e serviços do sistema. Aplicar
  tudo de uma vez pode remover funções que você usa (OneDrive, busca,
  componentes do Edge). Use só a fonte oficial, crie um ponto de restauração
  antes, aplique poucos ajustes por vez e evite as opções marcadas como
  avançadas/perigosas e a de desativar atualizações de segurança.
- **Link oficial:** https://github.com/ChrisTitusTech/winutil

## Fora da lista — e por quê

### AtlasOS — não recomendado para máquina de trabalho/estudo
É uma modificação profunda do Windows aplicada sobre uma instalação nova.
Pode deixar a máquina mais leve, mas cobra o preço em manutenção e
segurança: atualizações de recursos do Windows ficam de fora, voltar ao
Windows normal normalmente exige reinstalar tudo, e opções agressivas podem
desligar proteções. Para quem depende do computador todo dia, o risco não
compensa — as ferramentas acima entregam a maior parte do ganho sem trocar
o sistema.

## Ordem sugerida de uso num PC lento
1. **CrystalDiskInfo** — o disco está saudável?
2. **WizTree** — o disco está lotado? Libere espaço.
3. **Bulk Crap Uninstaller** — tire o que não usa.
4. **Autoruns** — corte o que inicia sem necessidade.
5. **BleachBit** — limpe temporários e cache.
6. Persistiu? Aí é hora de diagnóstico técnico: memória, temperatura,
   fonte e, em muitos casos, SSD + mais RAM.

---
Curadoria NeutralNet · @neutralnet.ia · Catálogo de Defeitos e Correções:
https://greysonramon.github.io/catalogo-web/
