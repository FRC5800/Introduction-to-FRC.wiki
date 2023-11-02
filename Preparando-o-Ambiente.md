# Descrição
Neste tópico prepararemos sua máquina com todas as ferramentas necessárias para programar o seu robô. Também contará com um detalhamento de cada uma. Serão discutidos os seguintes tópicos
- [Instalação das Game Tools](#game-tools)
- [Descrição de cada Game Tool](#descrição-das-game-tools)
- Instalação da WPILib
- Detalhamento das ferramentas da WPILib
- Bibliotecas de Terceiros
## Instalação das Game Tools
As game tools frc são usadas como ferramentas utilitárias, com diversos propósitos que vão desde se conectar ao robô a passar a imagem para o roboRio. Para instalar as ferramentas acesse o site da [NI FRC game tools](https://www.ni.com/en/support/downloads/drivers/download.frc-game-tools.html#479842)
## Descrição das Game Tools
Depois de instaladas e do computador ser reiniciado, será criado uma pasta com diversas game tools, cada uma com uma função. Abaixo está uma descrição de cada uma:
### FRC Driver Station
A Driver Station é o programa usado para controlar o robô. Quando o robô for conectado por WiFi ou por cabo no roboRio, a Driver Station irá automaticamente reconhecê-lo. O programa mostra informações como tensão da bateria, se há algum código no roboRio, os controles conectados e suas respectivas portas, etc. Este é o display padrão da Driver Station:

::::

Antes de passar a usá-la, primeiro passe o número da equipe para a Driver Station (caso o roboRio seja conectado sem o número da equipe, a Driver Station não o reconhecerá). Após isso, basta se conectar e passar a usá-la.
### roboRIO Imaging Tool
Essa ferramenta é usada para passar a imagem para o roboRio. A imagem é o software que será usado para ler e imterpretar o código. Muitas vezes será necessário repassar o código para a imagem do roboRio, então tenha esta ferramenta em mãos, porque ela é de extrema importância.
## Bibliotecas e Frameworks
### WPI Library
A WPILib é a  biblioteca usada na competição para integrar o código com  controlador principal, o RoboRio. Ele prove todo o leque de código usado na competição. Para instalá-la, acesse este [link](https://docs.wpilib.org/en/stable/docs/zero-to-robot/step-2/wpilib-setup.html) e siga os passos de instalação.
### Outras bibliotecas
Além da biblioteca principal, a WPILib, diversas outras bilbiotecas e frameworks são usados para integrar componentes eletrônicos no código. Abaixo estarão algumas das mais uasdas:
#### Phoenix Framework
Biblioteca própria da CTRE, é usada para integrar alguns controladores de motor e encoders da CTRE.
link de instalação Online: https://maven.ctr-electronics.com/release/com/ctre/phoenixpro/PhoenixProAnd5-frc2023-latest.json
#### Rev Library
Bilbioteca usada para integrar todos os dispositivos da Rev Robotics como o Spark Max e o Color Sensor V3.
Link de instalação Online: https://software-metadata.revrobotics.com/REVLib-2023.json
#### Kauai Labs
Biblioteca para integrar NavX-MXP, NavX-Micro, e Sensor Fusion.
Link de instalação Online: https://dev.studica.com/releases/2023/NavX.json
### Guia de instalação
Para instalar as bibliotecas/frameworks basta entrar no WPILib VS Code, clicar Ctrl+Shift-P e pesquisar por "**WPILib: Manage Vendor Libraries**"

::::

Depois basta selecionar a opção **Install new libraries (online)** e colar um o link da biblioteca/framework desejado

::::