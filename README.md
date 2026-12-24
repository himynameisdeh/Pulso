# Pulso

**🇧🇷 Português** · [🇺🇸 English](#english) · [🇪🇸 Español](#español)

Monitor de hardware para Windows. Junta num programa só o que normalmente exige vários: as especificações de cada peça, os sensores ao vivo e ferramentas para diagnosticar o computador. Não precisa instalar: é um arquivo só.

### Baixar

**[⬇ Baixar o Pulso (pacote completo)](https://github.com/himynameisdeh/Pulso/raw/main/download/Pulso-pacote-completo.zip)**

O pacote traz o programa, o driver de sensores e o código-fonte. Cada tela do programa tem um botão **?** que explica o que ela mostra. Extraia e abra o **Pulso.exe**.

Depois disso, o Pulso se atualiza sozinho: quando houver versão nova, aparece o botão **Atualizar** dentro do programa.

Versão atual: **2.22.4** · [O que mudou](atualizacao/NOVIDADES.md)

### O que ele mostra

- **Componentes:** processador, placa de vídeo, memória (pentes e slots), placa-mãe e BIOS, discos (saúde, temperatura e vida útil do SSD), monitores (avisa se estão abaixo dos Hz máximos), rede, periféricos e sistema.
- **Sensores ao vivo:** temperaturas, consumo e clocks, com mínimo e máximo.
- **Programas:** o que mais pesa no processador, na memória, no disco e no vídeo, com botão para fechar.
- **Histórico:** a última hora em gráficos e gravação dos sensores em planilha (CSV).
- **Teste de desempenho:** processador, memória e disco, com comparação entre testes.
- **Drivers e BIOS:** avisa o que está desatualizado e abre o site do fabricante.
- **Mini janela nos jogos** (Ctrl+Alt+O) com uso, temperatura e FPS.
- **Alertas** de temperatura, disco cheio e memória, e **relatório em PDF** do computador.
- **Nota de saúde do PC**, programas que iniciam com o Windows, limpeza de arquivos, bateria do notebook, ping contínuo, ficha do PC para compartilhar e testes rápidos de monitor, teclado, mouse e microfone.
- Modo claro e escuro, °C ou °F.

### Requisitos

- Windows 10 ou 11, 64 bits.
- Para a temperatura do processador: o driver gratuito [PawnIO](https://pawnio.eu) (o Pulso instala com um clique) e o programa aberto como administrador.

### Primeira vez

1. Abra o **Pulso.exe**. Se o Windows mostrar "O Windows protegeu o computador", clique em **Mais informações › Executar assim mesmo** (o programa não tem assinatura digital paga).
2. Aceite a permissão de administrador. Em computadores sem conta administradora, use o botão **Reabrir como administrador**.
3. Na tela **Processador**, clique em **Instalar driver de sensores**.

### Avisos do Windows

O Pulso é gratuito e não tem certificado de assinatura pago, então o Windows pode desconfiar dele por ser um programa novo e pouco baixado:

- **SmartScreen** ("O Windows protegeu o computador"): clique em **Mais informações › Executar assim mesmo**. Aparece só na primeira vez.
- **Controle Inteligente de Aplicativos** (Windows 11): se estiver ligado, ele pode bloquear o Pulso sem dar a opção de executar. Ele só pode ser desligado em **Segurança do Windows › Controle de aplicativos e do navegador** e, depois de desligado, não liga de novo sem reinstalar o Windows.
- **Antivírus**: alguns antivírus marcam programas novos sem assinatura como suspeitos (falso positivo). O código-fonte está no pacote completo e toda atualização automática é assinada pelo autor: o Pulso recusa qualquer versão sem essa assinatura. Se o Windows Defender bloquear, dá para enviar o arquivo para análise da Microsoft em [microsoft.com/wdsi/filesubmission](https://www.microsoft.com/wdsi/filesubmission).

Baixe o Pulso só pelo link desta página.

---

<a id="english"></a>
## 🇺🇸 English

Hardware monitor for Windows. It brings together in a single program what usually takes several: the specs of every part, live sensors and tools to diagnose the computer. No installation needed: it's a single file.

### Download

**[⬇ Download Pulso (full package)](https://github.com/himynameisdeh/Pulso/raw/main/download/Pulso-pacote-completo.zip)**

The package includes the program, the sensor driver and the source code. Every screen has a **?** button that explains it. Extract it and open **Pulso.exe**.

From then on, Pulso updates itself: when a new version is out, an **Atualizar** (update) button shows up inside the program.

Current version: **2.22.4** · [What's new](atualizacao/NOVIDADES.md)

### What it shows

- **Components:** processor, graphics card, memory (modules and slots), motherboard and BIOS, drives (health, temperature and SSD lifespan), monitors (warns when running below the maximum refresh rate), network, peripherals and system.
- **Live sensors:** temperatures, power and clocks, with minimum and maximum.
- **Programs:** what is using the most processor, memory, disk and GPU, with a button to close it.
- **History:** the last hour in charts, plus sensor logging to a spreadsheet (CSV).
- **Benchmark:** processor, memory and disk, with comparison between runs.
- **Drivers and BIOS:** flags outdated items and opens the manufacturer's site.
- **In-game overlay** (Ctrl+Alt+O) with usage, temperature and FPS.
- **Alerts** for temperature, full disk and memory, and a **PDF report** of the computer.
- **PC health score**, startup programs, junk file cleanup, laptop battery, continuous ping, a shareable PC spec card and quick monitor, keyboard, mouse and microphone tests.
- Light and dark mode, °C or °F.

The interface is in Brazilian Portuguese.

### Requirements

- Windows 10 or 11, 64-bit.
- For processor temperature: the free [PawnIO](https://pawnio.eu) driver (Pulso installs it in one click) and the program running as administrator.

### First run

1. Open **Pulso.exe**. If Windows shows "Windows protected your PC", click **More info › Run anyway** (the program has no paid code-signing certificate).
2. Accept the administrator prompt. On computers without an administrator account, use the **Reabrir como administrador** (reopen as administrator) button.
3. On the **Processador** (processor) screen, click **Instalar driver de sensores** (install sensor driver).

### Windows warnings

Pulso is free and has no paid code-signing certificate, so Windows may distrust it as a new, rarely downloaded program:

- **SmartScreen** ("Windows protected your PC"): click **More info › Run anyway**. It only shows the first time.
- **Smart App Control** (Windows 11): when on, it may block Pulso with no option to run it. It can only be turned off in **Windows Security › App & browser control**, and once off it can't be turned back on without reinstalling Windows.
- **Antivirus**: some antivirus programs flag new unsigned programs as suspicious (false positive). The source code is in the full package, and every automatic update is signed by the author: Pulso refuses any version without that signature. If Windows Defender blocks it, you can submit the file to Microsoft at [microsoft.com/wdsi/filesubmission](https://www.microsoft.com/wdsi/filesubmission).

Only download Pulso from the link on this page.

---

<a id="español"></a>
## 🇪🇸 Español

Monitor de hardware para Windows. Reúne en un solo programa lo que normalmente requiere varios: las especificaciones de cada pieza, los sensores en tiempo real y herramientas para diagnosticar el equipo. No hace falta instalarlo: es un solo archivo.

### Descargar

**[⬇ Descargar Pulso (paquete completo)](https://github.com/himynameisdeh/Pulso/raw/main/download/Pulso-pacote-completo.zip)**

El paquete trae el programa, el driver de sensores y el código fuente. Cada pantalla tiene un botón **?** que la explica. Descomprímelo y abre **Pulso.exe**.

A partir de ahí, Pulso se actualiza solo: cuando haya una versión nueva, aparece el botón **Atualizar** (actualizar) dentro del programa.

Versión actual: **2.22.4** · [Novedades](atualizacao/NOVIDADES.md)

### Qué muestra

- **Componentes:** procesador, tarjeta gráfica, memoria (módulos y ranuras), placa base y BIOS, discos (salud, temperatura y vida útil del SSD), monitores (avisa si funcionan por debajo de los Hz máximos), red, periféricos y sistema.
- **Sensores en tiempo real:** temperaturas, consumo y frecuencias, con mínimo y máximo.
- **Programas:** lo que más consume procesador, memoria, disco y gráfica, con botón para cerrarlo.
- **Historial:** la última hora en gráficos y registro de sensores en hoja de cálculo (CSV).
- **Prueba de rendimiento:** procesador, memoria y disco, con comparación entre pruebas.
- **Drivers y BIOS:** avisa lo que está desactualizado y abre la web del fabricante.
- **Ventana en juegos** (Ctrl+Alt+O) con uso, temperatura y FPS.
- **Alertas** de temperatura, disco lleno y memoria, e **informe en PDF** del equipo.
- **Nota de salud del PC**, programas que inician con Windows, limpieza de archivos, batería del portátil, ping continuo, ficha del PC para compartir y pruebas rápidas de monitor, teclado, ratón y micrófono.
- Modo claro y oscuro, °C o °F.

La interfaz está en portugués de Brasil.

### Requisitos

- Windows 10 u 11, 64 bits.
- Para la temperatura del procesador: el driver gratuito [PawnIO](https://pawnio.eu) (Pulso lo instala con un clic) y el programa abierto como administrador.

### Primera vez

1. Abre **Pulso.exe**. Si Windows muestra "Windows protegió su PC", haz clic en **Más información › Ejecutar de todas formas** (el programa no tiene firma digital de pago).
2. Acepta el permiso de administrador. En equipos sin cuenta de administrador, usa el botón **Reabrir como administrador**.
3. En la pantalla **Processador** (procesador), haz clic en **Instalar driver de sensores**.

### Avisos de Windows

Pulso es gratuito y no tiene certificado de firma de pago, así que Windows puede desconfiar de él por ser un programa nuevo y poco descargado:

- **SmartScreen** ("Windows protegió su PC"): haz clic en **Más información › Ejecutar de todas formas**. Solo aparece la primera vez.
- **Control inteligente de aplicaciones** (Windows 11): si está activado, puede bloquear Pulso sin opción de ejecutarlo. Solo se desactiva en **Seguridad de Windows › Control de aplicaciones y navegador** y, una vez desactivado, no se vuelve a activar sin reinstalar Windows.
- **Antivirus**: algunos antivirus marcan programas nuevos sin firma como sospechosos (falso positivo). El código fuente está en el paquete completo y cada actualización automática está firmada por el autor: Pulso rechaza cualquier versión sin esa firma. Si Windows Defender lo bloquea, puedes enviar el archivo a Microsoft en [microsoft.com/wdsi/filesubmission](https://www.microsoft.com/wdsi/filesubmission).

Descarga Pulso solo desde el enlace de esta página.

---

<sub>O driver PawnIO e seus módulos são do projeto [PawnIO](https://github.com/namazso/PawnIO.Setup) (namazso), sob licença LGPL 2.1. · The PawnIO driver and modules belong to the PawnIO project (namazso), LGPL 2.1. · El driver PawnIO y sus módulos pertenecen al proyecto PawnIO (namazso), LGPL 2.1.</sub>
