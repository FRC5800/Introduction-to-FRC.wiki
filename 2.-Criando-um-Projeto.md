# Criando um projeto
Depois da instalação da WPILib, estaram disponíveis diversas ferramentas próprias da biblioteca, e uma delas é o *WPILib VS Code* que será usado como sua IDE. Além dele, muitas outras ferramentas estão diponíveis, que serão descritas posteriormente. 

Para criar um projeto, abra o VS Code, clique Ctrl+Shift+P e pesquise por "**WPILib: Create a new project**"
::::
A seguinte tela será aberta:
::::
Nela, você especificará algumas características do seu projeto. Primeiramente selecione o seu "*Project type*", para isso clique em "select a project type", e clique nas seguintes opções: Template -> java -> Command Robot. Após isso, selecione a pasta na qual o projeto estará armazenado, junto com o nome do projeto e o número da equipe. O projeto será gerado automaticamente com um template padrão.
# Command Based Robot
Dentre os templates de código existentes, recomendamos o uso do Command Robot, por ser um template mais organizado e de fácil entendimento. Quando o projeto for criado, você se deparará com o template padrão de um Command Robot. Após a criação, abra as pastas src\main\java. Seu sistema de diretórios estará assim:
::::
Abaixo está a descrição da função de cada um dos diretórios e arquivos:
- /commands: nesta pasta estarão todos os comando que o robô conseguirá realizar, desde andar, virar, mover um braço, ligar um shooter, entre outros;
- /subsystems: Aqui estarão todos so subsystems do robô, que vão desde a tração a sistemas de shooter, intake, garra, entre outros;
- Constants.java: aqui estarão algumas constantes do código, valores que não devem ser alterados no código, exemplos: largura do robô, comprimento das rodas, etc;
- Main.java: o primeiro arquivo a ser rodado, tem o único papel de instânciar a classe **Robot**;
- Robot.java: tem o papel de controlar os estados do robô, quando ele está desabilitado, ou no modo autônomo ou no modo teleoperado. Além disso, ele também serve para instanciar a classe RobotContainer;
* RobotContainer.java: principal arquivo do código, nele serão instanciados todos os subsystems, controles e comandos criados no código, junto com o comando que será usado durante o modo autônomo do robô.
## Fluxo do código

Abaixo está um diagrama de como flui o código quando ele é mandado para o RoboRio:
::::
# Criando um subsystem
Para integrar os sistemas do robô no código, criamos um arquivo na pasta subsystems para cada um dos sistemas. Para isso clique com o botão direito do mouse em cima da pasta e selecione a opção "**Create a new class/command**". Na aba de seleção selecione "**Subsystem**".
::::
Nesse arquivo estarão todos os motores e sensores que aquele sistema utiliza. Para saber intregá-los da forma certo, veja qual o motor/sensor que o subsystems requere e instancie-o (baixe a bilioteca do fabricante se necessário). Cheque o código [exemplo de subsystems](https://github.com/FRC5800/Introduction-to-FRC/tree/master/src/main/java/frc/robot/subsystems) para visualizar sua construção.
# Criando um comando
Para integrar alguma função que o robô é capaz de realizar no código utilizamos os *comandos*, todos os comandos estarão na pasta */commands*. Para criar um comando clique com o botão direito do mouse em cima da pasta e selecione a opção "**Create a new class/command**". Na aba de seleção selecione "**Command**".
::::
Um comando é formado por 4 estruturas, que são:
- initialize: o método initialize() é rodado uma vez, quando o comando é iniciado.
- execute: o método execute() é rodado uma vez a cada 20ms (milisegundos). Ele se mantém assim até que o comando seja finalizado. É o execute() que realizará ba parte das atividades do comando.
- end: o método end() é rodado uma vez, quando o comando é finalizado.
- isFinished: o método isFinished() é usado para saber quando o comando deve acabar. Caso o método retorne *true*, o comando é finalizado, e o bloco de end() é rodado. A verificação do isFinished ocorrre também a cada 20ms.

A partir dessas 4 estruturas, a criação dos comandos passa a ser totalmente livre, e depende do objetivo do comando e que subsystem ele se utiliza. Veja o código [exemplo de comando](https://github.com/FRC5800/Introduction-to-FRC/blob/master/src/main/java/frc/robot/commands/MoveFoward.java) para visualizar seu funcionamento.
## addRequeriments
Em todo comando, em seu construtor, deve ser adicionado o método "**addRequeriments()**", que serve para especificar quais subsystems serão usados no comando. Isso ajuda a evitar possíveis erros, por exemplo, evitar que dois comando que usam o mesmo subsystem rodem ao mesmo tempo e gerem um conflito.
# Programando o RobotContainer
Após a criação dos subsystems e comandos, é hora de agrupar tudo em um só lugar. No RobotContainer serão criados os objetos de cada um dos subsystems, junto dos controles que serão usados para controlar o robô, os comandos e o comando do modo autônomo. Veja a posição de cada uma dessas estruturas:
- Subsystems: instancie antes do construtor;
- Controllers: instancie antes do construtor;
- Comandos/botões: todos os botões ficarão no método configureBindings();
- Autônomo: o comando usado durante o modo autônomo será retornado no método "**getAutonomous()**".]

Veja o código de [exemplo de RobotContainer](https://github.com/FRC5800/Introduction-to-FRC/blob/master/src/main/java/frc/robot/RobotContainer.java) para visualizar sua estrutura.
## Interligando um botão com um comando
A estrutura usada para interligar um comando com um botão do controle é a seguinte
``` java
new JoystickButton(controle, botão).quandoChamar(new comando());
Exemplo:
new JoystickButton(coDriverController, XboxController.Button.kA.value).onTrue(new MoveFoward(driveTrain, 2));
```
## Criando um autonomous
Durante o modo autônomo do robô, ele realiza apenas um comando. Há 3 principais formas de especificar qual comando será usado:
### Especificar diretamente
Há a possibilidade de passar o comando diretamente no método "**getAutonomous()**":
``` java
getAutonomous() {
    return comandoASerRodado();
}
```
### Classe Autos
Outra possibilidade é criar uma classe específica que armazenará todos os possíveis comandos a serem rodados. Essa abordagem é muito melhor quando comparada com a anterior, pois possibilita a criação prévia das possíveis rotinas que serão usados no autonoomous. Veja o código [exemplo de Autos](https://github.com/FRC5800/Introduction-to-FRC/blob/master/src/main/java/frc/robot/commands/Autos.java) para visualizar sua estrutura.
### Chooser
Por fim, a última forma de especificar o comando seria através de um *chooser*, que será usado para selecionar o comando a ser rodado através da **SmartDashBoard**. Confira o código [exemplo de RobotContainer](https://github.com/FRC5800/Introduction-to-FRC/blob/master/src/main/java/frc/robot/RobotContainer.java) para ver a sintaxe de criação de um chooser.
# Rodando o código no robô
Após criar todo o código, usamos a tool DriverStation para conectá-lo com o robô. Primeiramente ligue o robô e se conecte por cabo ou ao wifi do mesmo. Depois da conexão, abra a DriverStation, ela deve estar mais ou menos com essa aparência:
::::
Depois abra o VS Code e clique Shift+F5 para fazer deploy no código, depois do deploy a luz de RobotCode deverá ir de vermelho para verde
::::
Agora é só ligar o robô no modo desejado e pronto.