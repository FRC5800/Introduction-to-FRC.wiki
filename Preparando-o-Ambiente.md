# Descrição
Neste tópico prepararemos sua máquina com todas as ferramentas necessárias para programar o seu robô. Também contará com um detalhamento de cada uma. Serão discutidos os seguintes tópicos
- [Instalação das Game Tools](#game-tools)
- [Descrição de cada Game Tool](#descrição-das-game-tools)
- [Instalação da WPILib](#wpi-library)
- [Detalhamento das ferramentas da WPILib](#wpilib-vs-code)
- [Bibliotecas de Terceiros](#outras-bibliotecas)
# Instalação das Game Tools
As game tools frc são usadas como ferramentas utilitárias, com diversos propósitos que vão desde se conectar ao robô a passar a imagem para o roboRio. Para instalar as ferramentas acesse o site da [NI FRC game tools](https://www.ni.com/en/support/downloads/drivers/download.frc-game-tools.html#479842)
# Descrição das Game Tools
Depois de instaladas e do computador ser reiniciado, será criado uma pasta com diversas game tools, cada uma com uma função. Abaixo está uma descrição de cada uma:
## FRC Driver Station
A Driver Station é o programa usado para controlar o robô. Quando o robô for conectado por WiFi ou por cabo no roboRio, a Driver Station irá automaticamente reconhecê-lo. O programa mostra informações como tensão da bateria, se há algum código no roboRio, os controles conectados e suas respectivas portas, etc. Este é o display padrão da Driver Station:

![](https://github.com/FRC5800/Introduction-to-FRC/blob/master/Assets/driver_station_display.png)

Nela conseguimos ver 4 pastes importantes:
1. Logs do sistema;
2. Informações do robô: tensão da bateria, código, comunicação e presença de controles;
3. Modo de jogo: TeleOp (modo controlado pelo controle), Autonomous (modo autônomo), Teste (testa os sistemas do robô) e Practice (simula uma partida, com modo autônomo e TeleOp);
4. Aba de seleção, onde conseguimos ver o display principal, Informações sobre a conexão com o robô, Configurações, dispositivos, Informações de energia e CAN.

![](https://github.com/FRC5800/Introduction-to-FRC/blob/master/Assets/divisoes_driver_station.png)

Antes de passar a usá-la, primeiro passe o número da equipe para a Driver Station (caso o roboRio seja conectado sem o número da equipe, a Driver Station não o reconhecerá). Após isso, basta se conectar e passar a usá-la.

## roboRIO Imaging Tool
Essa ferramenta é usada para passar a imagem para o roboRio. A imagem é o software que será usado para ler e imterpretar o código. Muitas vezes será necessário repassar o código para a imagem do roboRio, então tenha esta ferramenta em mãos, porque ela é de extrema importância.

![](https://github.com/FRC5800/Introduction-to-FRC/blob/master/Assets/display_imaging_tool.png)

Quando houver conexão com o robô, o roboRio aparecerá em "**roboRio Targets**". Sempre que as Game Tools são baixadas, elas vem com a imagem mais atualizada do roboRio, então basta selecioná-la em "**Select Image**" e clicar em _Reformat_. Caso seja usado um micro SD para armazenar a imagem, basta clicar no botão **SD** do lado de **Select Image** que você será direcionado ao diretório da imagem. Depois, basta usar o balenaEtcher (recomendação da competição) ou qualquer app de boot (Ex: Rufus) para bootar o cartão SD.

# WPI Library
A WPILib é a biblioteca usada na competição para integrar o código com  controlador principal, o RoboRio. Ela prove todo o leque de código usado na competição. Para instalá-la, acesse este [link](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html) e siga os passos de instalação.
## WPILib VS Code
Vitual Studio Code é uma IDE da Microsoft usada para escrever e testar código. A biblioteca prove um próprio VS Code, configurado para o uso na competição. Essa será a IDE usada para programar o robô.
## WPILib Tools
Além da biblioteca, a WPILib vem com um grande conjunto de programas auxiliares. Quando baixada, ela gera uma pasta chamada "**WPILib Tools**" (Ex: 2023 WPILib Tools), nela estaram todas as tools. Há também a possibilidade de acessar as tools pelo _WPILib VS Code_, basta clicar Ctrl+Shift+P e pesquisar por "WPILib: Start Tool" , e selecionar a tool desejada. Abaixo serão descritas as principais:
### SmartDashBoard
Programa usado para visualização de alguns elementos no código. No código você consegue plotar alguns valores de variáveis, caso precisem de um monitoramento. É um software muito usado durante testes, que necessitam do valor final de algumas variáveis.
### ShuffleBoard
Extremamente parecido com a SmartDashBoard. Tem o mesmo layout e a mesma função. Porém ela carrega algumas funcionalidades que a SmartDashBoard não tem.
### RobotBuilder
Programa usado para auxiliar na construção do código do robô. Nele é possível instanciar motores, sensores e muitos outros componentes, que apareceram prontos no código.
### PathWeaver
Usado na criação de trajetórias autônomas. Com ele é possível desenhar possíveis trajetórias para o robô seguir autonomamente. Caso queira saber mais sobre a criação de trajetórias autônomas, confira a nossa documentação sobre o assunto: [TrajectoryJava](https://github.com/FRC5800/TrajectoryJava).
### SysId
Usado para fazer "System Identification", ou seja, encontrar o modelo matemática de um sistema mecânico. Com o SysId, é possível encontrar constantes sobre diversos sistemas do robô. Ele é muito usado nas trajetórias autônomas, que se utilizam desses valores para guiar o robô. Veja a documentação anterior para maiores informações.
### roboRIOTeamNumberSetter
Ferramenta simples para colocar o número da equipe no roboRio, além disso, é possível ver algumas informações, como o IP do controlador.

# Outras bibliotecas
Além da biblioteca principal, a WPILib, diversas outras bilbiotecas e frameworks são usados para integrar componentes eletrônicos no código. Abaixo estarão algumas das mais usadas:
## Phoenix Framework
Biblioteca própria da CTRE, é usada para integrar alguns controladores de motor e encoders da CTRE.
link de instalação Online: https://maven.ctr-electronics.com/release/com/ctre/phoenixpro/PhoenixProAnd5-frc2023-latest.json
## Rev Library
Bilbioteca usada para integrar todos os dispositivos da Rev Robotics como o Spark Max e o Color Sensor V3.
Link de instalação Online: https://software-metadata.revrobotics.com/REVLib-2023.json
## Kauai Labs
Biblioteca para integrar NavX-MXP, NavX-Micro, e Sensor Fusion.
Link de instalação Online: https://dev.studica.com/releases/2023/NavX.json
## Guia de instalação
Para instalar as bibliotecas/frameworks basta entrar no WPILib VS Code, clicar Ctrl+Shift-P e pesquisar por "**WPILib: Manage Vendor Libraries**"

![](https://github.com/FRC5800/Introduction-to-FRC/blob/master/Assets/manage_vendor_libraries.png)

Depois basta selecionar a opção **Install new libraries (online)** e colar o link de instalação online da biblioteca/framework desejado.

![](https://github.com/FRC5800/Introduction-to-FRC/blob/master/Assets/online_installation.png)