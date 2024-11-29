# Desenvolvimento explicação

## Vídeo com a execução do projeto






## Tela main.dart
Este código implementa a tela principal de um aplicativo Flutter com botões para navegar entre diferentes telas.

Estrutura: Usa StatelessWidget para criar a classe principal e uma tela inicial (TelaMenu) com botões estilizados.
Estilo: Utiliza ButtonStyle para personalizar os botões, incluindo cores, padding, tamanho e bordas arredondadas.
Navegação: Implementa Navigator.push para transitar entre telas. Cada botão direciona a uma tela específica (Equ, Ori, Cha, Per).
Componentes:
Image.network para exibir imagens a partir de URLs.
Scaffold para a estrutura básica de layout, com um Stack para sobreposição de elementos.
SizedBox para espaçamento entre os widgets.



```Dart
import 'package:flutter/material.dart';
import 'Ori.dart';
import 'Per.dart';
import 'Equ.dart';
import 'Cha.dart';

void main() {
  runApp(const MainApp());
}

class MainApp extends StatelessWidget {
  const MainApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      theme: ThemeData(
        scaffoldBackgroundColor:
            Color(0xFFEB0800), // Define a cor de fundo como transparente
      ),
      home: const TelaMenu(),
    );
  }
}

class TelaMenu extends StatelessWidget {
  const TelaMenu({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Stack(
        children: [
          // Adiciona o conteúdo acima da imagem de fundo
          Center(
            child: Column(
              children: [
                // Adiciona a linha com as imagens e o título
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    const SizedBox(
                        width: 10), // Espaçamento entre a imagem e o texto
                    const SizedBox(
                        width: 10), // Espaçamento entre o texto e a imagem
                    Image.network(
                      'img/titulo.png',
                      width: 300,
                    ),
                    const SizedBox(
                        width: 10), // Espaçamento entre o texto e a imagem
                  ],
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Equ(),
                      ),
                    );
                  },
                  child: Text("E Q U I P E"),
                  style: ButtonStyle(
                    backgroundColor:
                        MaterialStateProperty.all(Color(0xFFFF4714)),
                    foregroundColor:
                        MaterialStateProperty.all(Color(0xFFF1F2F2)),
                    padding: MaterialStateProperty.all(
                        EdgeInsets.symmetric(vertical: 25)),
                    minimumSize: MaterialStateProperty.all(Size(320, 0)),
                    shape: MaterialStateProperty.all(RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(10),
                    )),
                  ),
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Ori(),
                      ),
                    );
                  },
                  child: Text("J O G O   O R I G I N A L"),
                  style: ButtonStyle(
                    backgroundColor:
                        MaterialStateProperty.all(Color(0xFFFF4714)),
                    foregroundColor:
                        MaterialStateProperty.all(Color(0xFFF1F2F2)),
                    padding: MaterialStateProperty.all(
                        EdgeInsets.symmetric(vertical: 25)),
                    minimumSize: MaterialStateProperty.all(Size(320, 0)),
                    shape: MaterialStateProperty.all(RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(10),
                    )),
                  ),
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Cha(),
                      ),
                    );
                  },
                  child: Text("C H A S E    F U G I T I V E"),
                  style: ButtonStyle(
                    backgroundColor:
                        MaterialStateProperty.all(Color(0xFFFF4714)),
                    foregroundColor:
                        MaterialStateProperty.all(Color(0xFFF1F2F2)),
                    padding: MaterialStateProperty.all(
                        EdgeInsets.symmetric(vertical: 25)),
                    minimumSize: MaterialStateProperty.all(Size(320, 0)),
                    shape: MaterialStateProperty.all(RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(10),
                    )),
                  ),
                ),
                const SizedBox(height: 20),
                ElevatedButton(
                  onPressed: () {
                    Navigator.push(
                      context,
                      MaterialPageRoute(
                        builder: (context) => Per(),
                      ),
                    );
                  },
                  child: Text('P E R S O N A G E N S'),
                  style: ButtonStyle(
                    backgroundColor:
                        MaterialStateProperty.all(Color(0xFFFF4714)),
                    foregroundColor:
                        MaterialStateProperty.all(Color(0xFFF1F2F2)),
                    padding: MaterialStateProperty.all(
                        EdgeInsets.symmetric(vertical: 25)),
                    minimumSize: MaterialStateProperty.all(Size(320, 0)),
                    shape: MaterialStateProperty.all(RoundedRectangleBorder(
                      borderRadius: BorderRadius.circular(10),
                    )),
                  ),
                ),
                const SizedBox(height: 30),
              ],
            ),
          ),
        ],
      ),
    );
  }
}

```
<br>


## Tela Equipe
Apresenta informações sobre os integrantes da equipe.

Estrutura: Define uma lista de objetos Equipe que contém nome e imagem de cada membro.
Layout:
Usa um SingleChildScrollView para possibilitar a rolagem vertical.
Apresenta cada membro com um nome dentro de um Container estilizado e uma imagem abaixo.
Adiciona espaçamentos consistentes com SizedBox.
Estilo:
Personaliza a aparência com bordas arredondadas, imagens de fundo (BoxDecoration), e textos estilizados (TextStyle).
Implementa alinhamentos centralizados com Column e crossAxisAlignment.

```Dart
import 'package:flutter/material.dart';
import 'Equipe.dart';

final List<Equipe> equipe = [
  Equipe(
    nome: 'Arthur Victor',
    imagem: 'img/albimg/arthur.png',
  ),
  Equipe(
    nome: 'Denis Rocha',
    imagem: 'img/albimg/denis.png',
  ),
  Equipe(
    nome: 'Gabriel Toledo',
    imagem: 'img/albimg/gabriel.png',
  ),
  Equipe(
    nome: 'Isabella Correia',
    imagem: 'img/albimg/isabella.png',
  ),
  Equipe(
    nome: 'Juliana Dantas',
    imagem: 'img/albimg/juliana.png',
  ),
];

class Equ extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Equipe'),
        backgroundColor: const Color(0xFFEB0800),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: equipe.map((equipe) {
              return Column(
                children: [
                  SizedBox(
                    height: 30,
                  ),
                  Container(
                    width: 800,
                    height: 100,
                    padding: const EdgeInsets.fromLTRB(10, 0, 10, 10),
                    decoration: BoxDecoration(
                      image: DecorationImage(
                        image: NetworkImage('img/fundoTitulos.png'),
                        fit: BoxFit.fill,
                      ),
                    ),
                    child: Center(
                      child: Text(
                        equipe.nome,
                        style: TextStyle(
                          fontWeight: FontWeight.w900,
                          fontSize: 30,
                          color: Color(0xFFF1F2F2),
                        ),
                      ),
                    ),
                  ),
                  SizedBox(
                    height: 30,
                  ),
                  ClipRRect(
                    borderRadius: BorderRadius.circular(10),
                    child: Image.network(
                      equipe.imagem,
                      width: 300,
                    ),
                  ),
                  SizedBox(
                    height: 30,
                  ),
                ],
              );
            }).toList(),
          ),
        ),
      ),
    );
  }
}

```
<br>

## Tela Jogo Original
Exibe imagens do jogo original usando um carrossel de slides.

Estrutura:
Usa CarouselSlider para criar um carrossel interativo.
A lista original contém objetos com nome e imagem de cada slide.
Estilo:
Adiciona transições animadas entre slides, com opções como autoPlay e enlargeCenterPage.
As imagens e textos têm decoração personalizada.
Destaques:
Textos sobre imagens são exibidos dentro de Container com fundo opaco e bordas arredondadas.
Integração fluida entre o carrossel e o layout geral.

```Dart
import 'package:flutter/material.dart';
import 'Original.dart';
import 'package:carousel_slider/carousel_slider.dart';

final List<Original> original = [
  Original(
    nome: 'Keystone Kapers (1983)',
    imagem: 'img/key1.jpg',
  ),
  Original(
    nome: 'Keystone Kapers (1983)',
    imagem: 'img/key2.jpg',
  ),
  Original(
    nome: 'Keystone Kapers (1983)',
    imagem: 'img/key3.jpg',
  ),
  Original(
    nome: 'Keystone Kapers (1983)',
    imagem: 'img/key4.jpg',
  ),
  Original(
    nome: 'Keystone Kapers (1983)',
    imagem: 'img/key5.png',
  ),
];

class Ori extends StatelessWidget {
  const Ori({Key? key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Jogo Original'),
        backgroundColor: const Color(0xFFEB0800),
      ),
      body: Column(
        children: [
          SizedBox(height: 20), // Espaço acima do carrossel
          CarouselSlider.builder(
            itemCount: original.length,
            itemBuilder: (context, index, realIndex) {
              final _plataforma = original[index];
              return Column(
                mainAxisAlignment: MainAxisAlignment.center,
                children: [
                  Image.network(
                    _plataforma.imagem,
                    width: 250,
                    height: 250,
                    fit: BoxFit.contain,
                  ),
                  SizedBox(height: 40),
                  Container(
                    decoration: BoxDecoration(
                      color: const Color.fromARGB(
                          211, 0, 0, 0), // Cor de fundo do nome da plataforma
                      borderRadius: BorderRadius.circular(10),
                    ),
                    padding: const EdgeInsets.all(8.0),
                    child: Text(
                      _plataforma.nome,
                      textAlign: TextAlign.center,
                      style: const TextStyle(
                        fontSize: 25,
                        fontWeight: FontWeight.bold,
                        color: Colors.white, // Cor do texto
                      ),
                    ),
                  ),
                ],
              );
            },
            options: CarouselOptions(
              height: 500,
              enlargeCenterPage: true,
              autoPlay: true,
              autoPlayInterval: Duration(seconds: 3),
              autoPlayAnimationDuration: Duration(milliseconds: 800),
              enableInfiniteScroll: true,
              viewportFraction: 0.7,
            ),
          ),
        ],
      ),
    );
  }
}

```
<br>


## Tela Chase Fugitive
Apresenta as fases do jogo com descrição e imagens clicáveis.

Estrutura:
Lista chase contém detalhes de cada fase, incluindo nome, descrição e imagem.
As imagens das fases possuem comportamento clicável (GestureDetector) para abrir uma tela de descrição detalhada.
Componentes:
SingleChildScrollView para rolagem.
Layout organizado com Column e elementos centralizados.
Estilo:
Decoração das descrições em caixas estilizadas (BoxDecoration).
Diferenciação visual entre os títulos das fases e suas descrições.

```Dart
import 'package:flutter/material.dart';
import 'Chase.dart';

final List<Chase> chase = [
  Chase(
    nome: 'FASE 1 (LABIRINTO)',
    descricao:
        'NESTA FASE O OBJETIVO É DERROTAR OS AMIGOS DE HARRY HOOLIGAN E RESGATAR AS 3 CHAVES PARA CHEGAR AO PRÓXIMO ANDAR',
    imagem: 'img/fase1.png',
  ),
  Chase(
    nome: 'FASE 2 (ESTATUAS)',
    descricao:
        'NESTA FASE O OBJETIVO É DESVIAR DAS ESTÁTUAS PARA CHEGAR AO ELEVADOR E IR AO PRÓXIMO ANDAR',
    imagem: 'img/fase2.png',
  ),
  Chase(
    nome: 'FASE 3 (SALA DE SEGURANÇA)',
    descricao:
        'NESTA FASE O OBJETIVO É DESVIAR DOS LASERS, DESCOBRIR A SENHA SECRETA DA PORTA E IMPEDIR HARRY HOOLIGAN DE COMETER O ROUBO',
    imagem: 'img/fase3.png',
  ),
];

class Cha extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Chase Fugitive'),
        backgroundColor: const Color(0xFFEB0800),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: chase.map((chase) {
              return Column(
                children: [
                  SizedBox(
                    height: 30,
                  ),
                  Container(
                    width: 800,
                    height: 120,
                    padding: const EdgeInsets.fromLTRB(10, 0, 10, 10),
                    decoration: BoxDecoration(
                      image: DecorationImage(
                        image: NetworkImage('img/fundoTitulos.png'),
                        fit: BoxFit.fill,
                      ),
                    ),
                    child: Center(
                      child: Text(
                        chase.nome,
                        style: TextStyle(
                          fontWeight: FontWeight.w900,
                          fontSize: 20,
                          color: Color(0xFFF1F2F2),
                        ),
                      ),
                    ),
                  ),
                  SizedBox(
                    height: 30,
                  ),
                  ClipRRect(
                    borderRadius: BorderRadius.circular(10),
                    child: GestureDetector(
                      onTap: () {
                        Navigator.push(
                          context,
                          MaterialPageRoute(
                            builder: (context) {
                              return DescricaoChase(chase: chase);
                            },
                          ),
                        );
                      },
                      child: Image.network(
                        chase.imagem,
                        width: 300,
                      ),
                    ),
                  ),
                  SizedBox(
                    height: 30,
                  ),
                ],
              );
            }).toList(),
          ),
        ),
      ),
    );
  }
}

class DescricaoChase extends StatelessWidget {
  final Chase chase;

  DescricaoChase({required this.chase});

  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Descrição do Álbum'),
        backgroundColor: const Color(0xFFEB0800),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(
              horizontal: 45.0), // Adiciona padding horizontal
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: [
              SizedBox(
                height: 30,
              ),
              Container(
                width: 800,
                height: 100,
                padding: const EdgeInsets.fromLTRB(10, 0, 10, 10),
                decoration: BoxDecoration(
                  image: DecorationImage(
                    image: NetworkImage('img/fundoTitulos.png'),
                    fit: BoxFit.fill,
                  ),
                ),
                child: Center(
                  child: Text(
                    chase.nome,
                    style: TextStyle(
                      fontWeight: FontWeight.w900,
                      fontSize: 15,
                      color: Color(0xFFF1F2F2),
                    ),
                  ),
                ),
              ),
              SizedBox(
                height: 50,
              ),
              Container(
                padding: const EdgeInsets.all(
                    10), // Padding interno do container do texto
                decoration: BoxDecoration(
                  color: Color.fromARGB(
                      211, 0, 0, 0), // Cor de fundo do container do texto
                  borderRadius: BorderRadius.circular(10), // Borda arredondada
                ),
                child: Column(
                  crossAxisAlignment: CrossAxisAlignment.start,
                  children: [
                    Container(
                      padding: const EdgeInsets.all(8.0),
                      decoration: BoxDecoration(
                        color: Color(0xD2664F49), // Cor de fundo do título
                        borderRadius: BorderRadius.circular(10),
                      ),
                      child: Center(
                        child: Text(
                          'DESCRIÇÃO',
                          style: TextStyle(
                            fontSize: 22,
                            fontWeight: FontWeight.bold,
                            color: Colors.white, // Cor do texto do título
                          ),
                        ),
                      ),
                    ),
                    SizedBox(
                      height: 10,
                    ),
                    Text(
                      chase.descricao,
                      textAlign: TextAlign.center, // Alinha o texto no centro
                      style: TextStyle(
                        fontSize: 16,
                        fontWeight: FontWeight.bold,
                        color: Color(0xFFF1F2F2), // Cor do texto
                      ),
                    ),
                  ],
                ),
              ),
              SizedBox(
                height: 30,
              ),
              SizedBox(
                height: 10,
              ),
            ],
          ),
        ),
      ),
    );
  }
}

```
<br>

## Tela Personagens
Lista os personagens principais do jogo com suas imagens e nomes.

Estrutura:
Lista personagens com objetos contendo nome e imagem.
Elementos organizados verticalmente com Column dentro de um SingleChildScrollView.
Estilo:
Usa ClipRRect para bordas arredondadas das imagens.
Container estilizado para títulos com fundos decorativos e textos em destaque.

```Dart
import 'package:flutter/material.dart';
import 'Personagens.dart';

final List<Personagens> personagens = [
  Personagens(
    nome: 'Harry Hooligan',
    imagem: 'img/albimg/harry.png',
  ),
  Personagens(
    nome: 'Kelly Keystone',
    imagem: 'img/albimg/kelly.png',
  ),
];

class Per extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Personagens'),
        backgroundColor: const Color(0xFFEB0800),
      ),
      body: SingleChildScrollView(
        child: Padding(
          padding: const EdgeInsets.symmetric(horizontal: 45.0),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.center,
            children: personagens.map((equipe) {
              return Column(
                children: [
                  SizedBox(
                    height: 30,
                  ),
                  Container(
                    width: 800,
                    height: 120,
                    padding: const EdgeInsets.fromLTRB(10, 0, 10, 10),
                    decoration: BoxDecoration(
                      image: DecorationImage(
                        image: NetworkImage('img/fundoTitulos.png'),
                        fit: BoxFit.fill,
                      ),
                    ),
                    child: Center(
                      child: Text(
                        equipe.nome,
                        style: TextStyle(
                          fontWeight: FontWeight.w900,
                          fontSize: 30,
                          color: Color(0xFFF1F2F2),
                        ),
                      ),
                    ),
                  ),
                  SizedBox(
                    height: 30,
                  ),
                  ClipRRect(
                    borderRadius: BorderRadius.circular(10),
                    child: Image.network(
                      equipe.imagem,
                      width: 300,
                    ),
                  ),
                  SizedBox(
                    height: 30,
                  ),
                ],
              );
            }).toList(),
          ),
        ),
      ),
    );
  }
}

```
<br>



