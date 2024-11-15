# Codigos

## Main/Introdução
``` Dart
import 'package:flutter/material.dart';
import 'biography.dart';

void main() => runApp(MyApp());

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: LoadingScreen(),
    );
  }
}

// Dados dinâmicos para a tela de carregamento
class LoadingContent {
  final String title;
  final String subtitle;
  final String imageUrl;
  final String atariLogoUrl;
  final String chuckECheeseLogoUrl;

  LoadingContent({
    required this.title,
    required this.subtitle,
    required this.imageUrl,
    required this.atariLogoUrl,
    required this.chuckECheeseLogoUrl,
  });
}

// Conteúdo da tela de carregamento
final loadingContent = LoadingContent(
  title: 'Nolan Bushnell',
  subtitle: 'Fundador da Atari\ne do Chuck E. Cheese\'s',
  imageUrl:
      'https://www.dropbox.com/scl/fi/fmbh51en93buq179mmdbk/9287038539_d59388c3d6_b-removebg-preview.png?rlkey=l1q5ct0xdwr0iqz16xhs6spg0&st=nl6efltz&raw=1',   
atariLogoUrl:
      'https://www.dropbox.com/scl/fi/oh8ishryv0686czpbysi1/Atari.png?rlkey=tv7s2ddl0tz9qi0sty8ga32zo&st=68oyuckt&raw=1',
  chuckECheeseLogoUrl:
      'https://www.dropbox.com/scl/fi/k56hhojr3g1j6tk27838y/download-removebg-preview.png?rlkey=eatcge0le9ew5srntitnc2bac&st=ttblygc5&raw=1', // 
);

class LoadingScreen extends StatefulWidget {
  @override
  _LoadingScreenState createState() => _LoadingScreenState();
}

class _LoadingScreenState extends State<LoadingScreen>
    with TickerProviderStateMixin {
  late AnimationController _controller;
  late Animation<double> _animation;

  @override
  void initState() {
    super.initState();

    _controller = AnimationController(
      duration: const Duration(seconds: 2),
      vsync: this,
    );
    _animation = CurvedAnimation(parent: _controller, curve: Curves.easeIn);

    _controller.forward();

    Future.delayed(Duration(seconds: 3), () {
      _controller.reverse().then((_) {
        Navigator.of(context).pushReplacement(
          MaterialPageRoute(builder: (context) => BiographyScreen()),
        );
      });
    });
  }

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Container(
        decoration: BoxDecoration(
          gradient: LinearGradient(
            begin: Alignment.topCenter,
            end: Alignment.bottomCenter,
            colors: [
              Colors.grey.shade300,
              Colors.grey.shade500,
            ],
          ),
        ),
        child: FadeTransition(
          opacity: _animation,
          child: Center(
            child: Column(
              mainAxisSize: MainAxisSize.min,
              crossAxisAlignment: CrossAxisAlignment.center,
              children: [
                Text(
                  loadingContent.title,
                  style: TextStyle(
                    fontFamily: 'Roboto',
                    fontSize: 30,
                    fontWeight: FontWeight.bold,
                    letterSpacing: 1.2,
                    color: Colors.black87,
                  ),
                ),
                SizedBox(height: 10),
                Row(
                  mainAxisAlignment: MainAxisAlignment.center,
                  children: [
                    Image.network(
                      loadingContent.atariLogoUrl,
                      width: 70,
                      height: 70,
                    ),
                    SizedBox(width: 30),
                    Image.network(
                      loadingContent.chuckECheeseLogoUrl,
                      width: 70,
                      height: 70,
                    ),
                  ],
                ),
                SizedBox(height: 20),
                Text(
                  loadingContent.subtitle,
                  style: TextStyle(
                    fontFamily: 'Roboto',
                    fontSize: 18,
                    fontWeight: FontWeight.normal,
                    color: Colors.black54,
                    letterSpacing: 1.0,
                    height: 1.5,
                  ),
                  textAlign: TextAlign.center,
                ),
                SizedBox(height: 20),
                Image.network(
                  loadingContent.imageUrl,
                  width: 220,
                  height: 220,
                ),
              ],
            ),
          ),
        ),
      ),
    );
  }
}
```
***

## Biografia ou Biography(Porque somos chiques)
``` Dart
import 'package:flutter/material.dart';
import 'Atari.dart';

class BiographyScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Colors.grey[300],
        elevation: 0,
        title: Text(
          'Biografia',
          style: TextStyle(
            color: Colors.black,
            fontSize: 24,
            fontWeight: FontWeight.bold,
          ),
        ),
        centerTitle: true,
        actions: [
          Padding(
            padding:
                const EdgeInsets.only(right: 8.0), // Aproxima a seta da borda
            child: IconButton(
              icon: Icon(Icons.arrow_forward_ios, color: Colors.black),
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (context) => AtariScreen()),
                );
              },
            ),
          ),
        ],
      ),
      body: Container(
        color: Colors.grey[300],
        padding: EdgeInsets.symmetric(horizontal: 20, vertical: 10),
        child: SingleChildScrollView(
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              _buildBiographySection(
                context,
                imageUrl:
                    'https://www.dropbox.com/scl/fi/q4n238b5iqrd2qfltdw8h/download.jpg?rlkey=zf4fasbven2ouyb6d73wu93r9&st=e7f8qu2b&raw=1',
                text:
                    'Nolan Kay Bushnell nasceu em Clearfield, Utah, Estados Unidos em 1943. Ele sempre teve um fascínio por tecnologia e eletrônica, o que o levou a estudar engenharia elétrica na Universidade de Utah. Durante seu tempo como estudante universitário, Bushnell começou a desenvolver um interesse por jogos de arcade e computadores, tendo sido exposto aos primeiros conceitos de computação gráfica e jogos eletrônicos em um ambiente acadêmico.',
              ),
              SizedBox(height: 20),
              _buildBiographySection(
                context,
                imageUrl:
                    'https://www.dropbox.com/scl/fi/8p0wtdp161gdufmyd7xh5/nolan2.webp?rlkey=orw7yrdo77v1xcduuxmd84fku&st=kowluezb&raw=1',
                text:
                    'Após a formatura, Bushnell mudou-se de Utah para a Califórnia na esperança de ser contratado pela Disney, mas a empresa não tinha o hábito de contratar recém-formados. Em vez disso, Bushnell trabalhou como engenheiro elétrico na Ampex. Na Ampex, ele conheceu o colega Ted Dabney e descobriu que eles tinham um interesse comum. Bushnell compartilhou sua ideia de uma pizzaria com videogames com Dabney, e levou Dabney ao laboratório de informática do Laboratório de Inteligência Artificial de Stanford para mostrar-lhe o Spacewar.',
              ),
            ],
          ),
        ),
      ),
    );
  }

  Widget _buildBiographySection(BuildContext context,
      {required String imageUrl, required String text}) {
    return Container(
      decoration: BoxDecoration(
        color: Colors.white,
        borderRadius: BorderRadius.circular(15),
        boxShadow: [
          BoxShadow(
            color: Colors.black.withOpacity(0.1),
            blurRadius: 10,
            offset: Offset(0, 5),
          ),
        ],
      ),
      child: Column(
        children: [
          ClipRRect(
            borderRadius: BorderRadius.vertical(top: Radius.circular(15)),
            child: Image.network(
              imageUrl,
              width: double.infinity,
              height: 200,
              fit: BoxFit.cover,
            ),
          ),
          Padding(
            padding: EdgeInsets.all(16),
            child: Text(
              text,
              style: TextStyle(fontSize: 16, color: Colors.black87),
              textAlign: TextAlign.justify,
            ),
          ),
        ],
      ),
    );
  }
}
```
***
## Atari
``` Dart
import 'package:flutter/material.dart';
import 'package:url_launcher/url_launcher.dart';
import 'Pizza.dart';

class AtariScreen extends StatelessWidget {
  // Função para abrir um link externo
  void _launchURL() async {
    const url = 'https://www.atari.com';
    if (await canLaunch(url)) {
      await launch(url);
    } else {
      throw 'Não foi possível abrir o link $url';
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Colors.grey[300],
        elevation: 0,
        automaticallyImplyLeading: false,
        title: Row(
          mainAxisAlignment: MainAxisAlignment.spaceBetween,
          children: [
            IconButton(
              icon: Icon(Icons.arrow_back_ios, color: Colors.black),
              onPressed: () {
                Navigator.pop(context); // Navegação para a tela anterior
              },
            ),
            Row(
              children: [
                Text(
                  '1972',
                  style: TextStyle(
                    color: Colors.black,
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                SizedBox(width: 10),
                GestureDetector(
                  onTap: _launchURL,
                  child: Image.network(
                    'https://www.dropbox.com/scl/fi/oh8ishryv0686czpbysi1/Atari.png?rlkey=tv7s2ddl0tz9qi0sty8ga32zo&st=68oyuckt&raw=1',
                    width: 40,
                    height: 40,
                  ),
                ),
                SizedBox(width: 10),
                Text(
                  '1978',
                  style: TextStyle(
                    color: Colors.black,
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ],
            ),
            IconButton(
              icon: Icon(Icons.arrow_forward_ios, color: Colors.black),
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (context) => PizzaScreen()),
                );
                // Navegação para a PizzaScreen
              },
            ),
          ],
        ),
      ),
      body: SingleChildScrollView(
        child: Container(
          color: Colors.redAccent,
          padding: EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              Text(
                'Co-fundador e CEO',
                style: TextStyle(
                  color: Colors.black,
                  fontSize: 16,
                  fontWeight: FontWeight.bold,
                ),
                textAlign: TextAlign.left,
              ),
              Text(
                'Fundada em: 1972',
                style: TextStyle(
                  color: Colors.black,
                  fontSize: 16,
                  fontWeight: FontWeight.bold,
                ),
                textAlign: TextAlign.left,
              ),
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                children: [
                  Image.network(
                    'https://www.dropbox.com/scl/fi/w6sx2i4vbcjyhrhs7mpkm/Corbis-RR018990.jpg?rlkey=bvqh9gg2ktfjyi99lbhpfshk8&st=yqrtlui5&raw=1',
                    width: 100,
                    height: 100,
                    fit: BoxFit.cover,
                  ),
                  Image.network(
                    'https://www.dropbox.com/scl/fi/4942l2l32ror9ylk5re3d/ted_dabney.jpg?rlkey=38divcg21ubb18zp2kyvsp4le&st=w3wbnwss&raw=1',
                    width: 100,
                    height: 100,
                    fit: BoxFit.cover,
                  ),
                ],
              ),
              SizedBox(height: 10),
              Text(
                'Bushnell, junto com Ted Dabney, foi cofundador da Atari, pioneira na indústria de videogames, que lançou Pong e se tornou uma das maiores empresas de tecnologia e entretenimento da época.',
                style: TextStyle(
                  color: Colors.black,
                  fontSize: 16,
                  fontWeight: FontWeight.bold,
                ),
                textAlign: TextAlign.left,
              ),
              SizedBox(height: 20),
              Column(
                children: [
                  Text(
                    '1° Processo de games da história',
                    style: TextStyle(
                      color: Colors.black,
                      fontSize: 16,
                      fontWeight: FontWeight.bold,
                    ),
                  ),
                  SizedBox(height: 10),
                  Row(
                    mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                    children: [
                      Image.network(
                        'https://www.dropbox.com/scl/fi/btej75jyjt7anld3gnk9t/378001571-42caa4b7-c8f1-4951-8cdc-1618b6e236d8.jpg?rlkey=wrxr9n6wqkphcrubyzacnmbya&st=pz36digj&raw=1',
                        width: 150,
                        height: 150,
                        fit: BoxFit.cover,
                      ),
                      Text(
                        'vs',
                        style: TextStyle(
                          color: Colors.black,
                          fontSize: 18,
                          fontWeight: FontWeight.bold,
                        ),
                      ),
                      Image.network(
                        'https://www.dropbox.com/scl/fi/1h5a4wq6vzvda2h02spwp/378000996-37fb28d2-46c0-487f-8019-2111fc15e94c.jpg?rlkey=s4rfn13kqsqf179cc20tkwzey&st=xqxl9yit&raw=1',
                        width: 150,
                        height: 150,
                        fit: BoxFit.cover,
                      ),
                    ],
                  ),
                ],
              ),
              SizedBox(height: 20),
              Text(
                'Pong foi lançado oficialmente em novembro de 1972 e fez muito sucesso, levando a muitas versões. A Magnavox processou a Atari, alegando plágio do conceito do tênis de mesa. Foi o primeiro processo judicial envolvendo um videogame na história. Atari concordou em pagar 700 mil dólares à Magnavox e dar-lhes um ano de acesso aos produtos da Atari. Devido a isso, Bushnell atrasou lançamentos de novos jogos e omitiu informações quando a Magnavox visitou a Atari.',
                style: TextStyle(
                  color: Colors.black,
                  fontSize: 16,
                  fontWeight: FontWeight.bold,
                ),
                textAlign: TextAlign.left,
              ),
              SizedBox(height: 20),
              Container(
                padding: EdgeInsets.all(12),
                margin: EdgeInsets.symmetric(vertical: 20),
                decoration: BoxDecoration(
                  color: Colors.white,
                  borderRadius: BorderRadius.circular(10),
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.1),
                      blurRadius: 5,
                      offset: Offset(0, 3),
                    ),
                  ],
                ),
                child: Text(
                  'Em 1976, a Atari foi vendida para a Warner Communications por cerca de 28 milhões de dólares. Bushnell, no entanto, permaneceu brevemente na empresa após a venda, mas conflitos com a administração da Warner o levaram a deixar a Atari em 1978.',
                  style: TextStyle(
                    color: Colors.black,
                    fontSize: 16,
                    fontWeight: FontWeight.bold,
                  ),
                  textAlign: TextAlign.center,
                ),
              ),
              Align(
                alignment: Alignment.bottomCenter,
                child: Image.network(
                  'https://www.dropbox.com/scl/fi/auig9s0mxzf3il0lizbcg/atari-ad_480x480.webp?rlkey=o2kliwfyzk5qhgr863zmb45eo&st=j1kw8uvg&raw=1',
                  width: 200,
                  height: 200,
                ),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

## Pizza
``` Dart
import 'package:flutter/material.dart';
import 'package:url_launcher/url_launcher.dart';
import 'Empresas.dart';

class PizzaScreen extends StatelessWidget {
  // Função para abrir o link da pizzaria
  void _launchURL() async {
    const url = 'https://www.chuckecheese.com';
    if (await canLaunch(url)) {
      await launch(url);
    } else {
      throw 'Não foi possível abrir o link $url';
    }
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Colors.grey[300],
        elevation: 0,
        automaticallyImplyLeading: false,
        title: Row(
          mainAxisAlignment: MainAxisAlignment.spaceBetween,
          children: [
            IconButton(
              icon: Icon(Icons.arrow_back_ios, color: Colors.black),
              onPressed: () {
                Navigator.pop(context); // Navegação para a tela anterior
              },
            ),
            Row(
              children: [
                Text(
                  '1977',
                  style: TextStyle(
                    color: Colors.black,
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                  ),
                ),
                SizedBox(width: 10),
                GestureDetector(
                  onTap: _launchURL,
                  child: Image.network(
                    'https://www.dropbox.com/scl/fi/movqw5n14ubejxbuhkbn4/Chuck_E_Cheese_Logo-removebg-preview.png?rlkey=cme9dvdz3lusbg5mwz8rs45pl&st=9u6n0fdh&raw=1',
                    width: 55,
                    height: 55,
                  ),
                ),
                SizedBox(width: 10),
                Text(
                  '1984',
                  style: TextStyle(
                    color: Colors.black,
                    fontSize: 20,
                    fontWeight: FontWeight.bold,
                  ),
                ),
              ],
            ),
            IconButton(
              icon: Icon(Icons.arrow_forward_ios, color: Colors.black),
              onPressed: () {
                Navigator.push(
                  context,
                  MaterialPageRoute(builder: (context) => EmpresasScreen()),
                ); // Adicione a navegação para a próxima tela aqui
              },
            ),
          ],
        ),
      ),
      body: SingleChildScrollView(
        child: Container(
          color: Colors.grey[100],
          padding: EdgeInsets.all(16),
          child: Column(
            crossAxisAlignment: CrossAxisAlignment.stretch,
            children: [
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                children: [
                  Image.network(
                    'https://www.dropbox.com/scl/fi/sqb40din8du88bdq1b5ai/nolan11.webp?rlkey=x1asyj35b0st43gd8prjoumc0&st=6pd5co88&raw=1',
                    width: 150,
                    height: 100,
                    fit: BoxFit.cover,
                  ),
                  Image.network(
                    'https://www.dropbox.com/scl/fi/rqxjuivt84x39x1453i0w/unnamed.jpg?rlkey=ok2g9x5qyk7j3dl9mfvxxae9a&st=ui4nbs80&raw=1',
                    width: 150,
                    height: 100,
                    fit: BoxFit.cover,
                  ),
                ],
              ),
              SizedBox(height: 10),
              // Caixas de texto após as duas fotos
              Container(
                padding: EdgeInsets.all(12),
                margin: EdgeInsets.symmetric(vertical: 8),
                decoration: BoxDecoration(
                  color: Colors.white,
                  borderRadius: BorderRadius.circular(10),
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.1),
                      blurRadius: 5,
                      offset: Offset(0, 3),
                    ),
                  ],
                ),
                child: Text(
                  'Em 1977, a empresa Chuck E. Cheese foi criada para misturar pizza e entretenimento.',
                  style: TextStyle(
                    color: Colors.black,
                    fontSize: 14,
                    fontWeight: FontWeight.normal,
                  ),
                  textAlign: TextAlign.center,
                ),
              ),
              Container(
                padding: EdgeInsets.all(12),
                margin: EdgeInsets.symmetric(vertical: 8),
                decoration: BoxDecoration(
                  color: Colors.white,
                  borderRadius: BorderRadius.circular(10),
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.1),
                      blurRadius: 5,
                      offset: Offset(0, 3),
                    ),
                  ],
                ),
                child: Text(
                  'Foi a primeira franquia a usar animatrônicos como parte de sua proposta.',
                  style: TextStyle(
                    color: Colors.black,
                    fontSize: 14,
                    fontWeight: FontWeight.normal,
                  ),
                  textAlign: TextAlign.center,
                ),
              ),
              Container(
                padding: EdgeInsets.all(12),
                margin: EdgeInsets.symmetric(vertical: 8),
                decoration: BoxDecoration(
                  color: Colors.white,
                  borderRadius: BorderRadius.circular(10),
                  boxShadow: [
                    BoxShadow(
                      color: Colors.black.withOpacity(0.1),
                      blurRadius: 5,
                      offset: Offset(0, 3),
                    ),
                  ],
                ),
                child: Text(
                  'Bushnell deixou a empresa após ela declarar falência e ser adquirida pela ShowBiz Pizza.',
                  style: TextStyle(
                    color: Colors.black,
                    fontSize: 14,
                    fontWeight: FontWeight.normal,
                  ),
                  textAlign: TextAlign.center,
                ),
              ),
              SizedBox(height: 10),
              Text(
                'Chuck E. Cheese\'s foi uma das inspirações para o jogo',
                style: TextStyle(
                  color: Colors.black,
                  fontSize: 16,
                  fontWeight: FontWeight.bold,
                ),
                textAlign: TextAlign.center,
              ),
              SizedBox(height: 10),
              Image.network(
                'https://www.dropbox.com/scl/fi/45x9jr88jdsiwpesuv4bz/263974.jpg?rlkey=pv9q4nddjfgkd78zl24f7ce4q&st=roptxxmx&raw=1',
                width: double.infinity,
                height: 180,
                fit: BoxFit.cover,
              ),
              SizedBox(height: 5),
              Text(
                'Five Nights at Freddy\'s',
                style: TextStyle(
                  color: Colors.black54,
                  fontSize: 16,
                  fontStyle: FontStyle.italic,
                ),
                textAlign: TextAlign.center,
              ),
            ],
          ),
        ),
      ),
    );
  }
}

```
***

## Empresas
``` Dart
import 'package:flutter/material.dart';
import 'package:url_launcher/url_launcher.dart';
import 'Premios.dart';

class EmpresasScreen extends StatefulWidget {
  @override
  _EmpresasScreenState createState() => _EmpresasScreenState();
}

class _EmpresasScreenState extends State<EmpresasScreen> {
  int currentIndex = 0;
  final List<Map<String, dynamic>> empresas = [
    {
      'nome': 'AMPEX',
      'logo':
          'https://www.dropbox.com/scl/fi/fo8l7cnr78h22c3lzqogn/377977607-299e19f6-6545-4ce1-97db-25a9f04f5f57-removebg-preview.png?rlkey=jgbsr4kpnlv1jyukrc0l6ybbj&st=dkd2g99s&raw=1',
      'url': 'https://www.ampex.com',
    },
    {
      'nome': 'CATALYST',
      'logo':
          'https://www.dropbox.com/scl/fi/ej0mjt6ulfexoaco2ok1e/377983206-b4240c8c-1020-4dbd-ab28-21f680653a9f.png?rlkey=5pob2ubj4bzxvtijpvpl8ufz4&st=jcn5u2p3&raw=1',
      'url': 'https://www.catalyst.com',
    },
    {
      'nome': 'Androbot',
      'logo':
          'https://www.dropbox.com/scl/fi/gu112rlwjr16c0iza3jyd/377984106-0c10ab93-e689-4360-b93a-14c50e3710bc.jpg?rlkey=1yayhxprn9x880piaxq6enofn&st=x0j1djg0&raw=1',
      'url': 'http://www.theoldrobots.com/bob.html',
    },
    {
      'nome': 'Axlon, Inc. ',
      'logo':
          'https://www.dropbox.com/scl/fi/pvdgragg8n6ie732joq33/377986768-22b78867-0679-4c14-b3fb-4ea57d8478d2.jpg?rlkey=2qgtc9o70inmbsi86rkclecb9&st=rar48463&raw=1',
      'url': 'https://shop.hasbro.com/pt-br',
    },
    {
      'nome': 'Etak, Inc.',
      'logo':
          'https://www.dropbox.com/scl/fi/cdvme0xpf2tn8aw2mo6og/377987766-6b7e206d-a4c3-4e09-82c1-b04556fd4568.jpg?rlkey=tasimpvgh5quxzuhodtqpectg&st=xze0nqz5&raw=1',
      'url': '',
    },
    {
      'nome': 'ByVideo, Inc.',
      'url': '',
    },
    {
      'nome': 'uWink, Inc.',
      'logo':
          'https://www.dropbox.com/scl/fi/xocojxw77qx19p78uksxm/377989211-804b4c00-885c-486a-a9f3-f411246b1229.png?rlkey=vsy4bx1rjl53vco2q4ua3u5zr&st=c3w30ruf&raw=1',
      'url': '',
    },
    {
      'nome': 'BrainRush ',
      'logo':
          'https://www.dropbox.com/scl/fi/mhour31gbnvb880l2q1fz/377993442-4bf69056-5f86-4fdd-9075-ececd3567702.png?rlkey=i3lg00quw449buuav35b5xqu7&st=21pisoun&raw=1',
      'url': '',
    },
    {
      'nome': 'X2 Games',
      'logo':
          'https://www.dropbox.com/scl/fi/mwxbxd48hlrgcyca1u27r/377993863-a7d28c06-19b5-44e3-ae36-ab3a86092931.jpg?rlkey=5ivqay483kthicxw1h2xzffnq&st=dqmrbu5v&raw=1',
      'url': 'https://www.linkedin.com/company/x2-games/about/',
    },
    {
      'nome': 'Modal VR',
      'logo':
          'https://www.dropbox.com/scl/fi/3u9aowcjgcuka97adlnw3/377996013-42c2a20d-43ac-46e7-b3fe-5cf0ea705226.jpg?rlkey=hvuin32f549sn4fy6hbk7da9n&st=soay527t&raw=1',
      'url': 'https://www.linkedin.com/company/modal-vr/',
    },
  ];

  void _launchURL(String url) async {
    if (await canLaunch(url)) {
      await launch(url);
    } else {
      throw 'Não foi possível abrir o link $url';
    }
  }

  @override
  void initState() {
    super.initState();
    _startAutoSwitch();
  }

  void _startAutoSwitch() {
    Future.delayed(Duration(seconds: 5), () {
      if (mounted) {
        setState(() {
          currentIndex = (currentIndex + 2) % empresas.length;
        });
        _startAutoSwitch(); // Chama novamente para manter o ciclo
      }
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Colors.grey[300],
        elevation: 0,
        leading: IconButton(
          icon: Icon(Icons.arrow_back, color: Colors.black),
          onPressed: () {
            Navigator.pop(context); // Retorna para a tela Pizza
          },
        ),
        title: Row(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text(
              'Empresas',
              style: TextStyle(
                  color: Colors.black,
                  fontSize: 24,
                  fontWeight: FontWeight.bold),
            ),
            SizedBox(width: 10),
            Icon(Icons.apartment, color: Colors.black, size: 30),
          ],
        ),
        actions: [
          IconButton(
            icon: Icon(Icons.arrow_forward, color: Colors.black),
            onPressed: () {
              Navigator.push(
                context,
                MaterialPageRoute(builder: (context) => PremiosScreen()),
              ); // Adicione a navegação para a próxima tela aqui
            },
          ),
        ],
      ),
      body: Container(
        color: Colors.brown[200],
        padding: EdgeInsets.all(16),
        child: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                children: List.generate(2, (index) {
                  int empresaIndex = (currentIndex + index) % empresas.length;
                  return GestureDetector(
                    onTap: () => _launchURL(empresas[empresaIndex]['url']),
                    child: Column(
                      mainAxisSize: MainAxisSize.min,
                      children: [
                        Image.network(
                          empresas[empresaIndex]['logo'],
                          width: 100,
                          height: 80,
                          fit: BoxFit.contain,
                        ),
                      ],
                    ),
                  );
                }),
              ),
            ],
          ),
        ),
      ),
    );
  }

  @override
  void dispose() {
    super.dispose();
    // Limpeza de qualquer recurso se necessário
  }
}

```
***
## Prêmios
``` Dart
import 'package:flutter/material.dart';
import 'package:url_launcher/url_launcher.dart';

class PremiosScreen extends StatefulWidget {
  @override
  _PremiosScreenState createState() => _PremiosScreenState();
}

class _PremiosScreenState extends State<PremiosScreen> {
  int currentIndex = 0;
  final List<Map<String, dynamic>> premios = [
    {
      'nome': 'IEEE Masaru Ibuka Award',
      'imagem':
          'https://www.dropbox.com/scl/fi/pg3k7x272ws5rtcdae5wz/Ulrich_Reimers_IEEE_Masaru_Ibuka_Award_Medaille.jpg?rlkey=l1p52bik9gmym58blvd68vwmk&st=voyp7tug&raw=1',
    },
    {
      'nome': 'British Academy of Film and Television Arts',
      'imagem':
          'https://www.dropbox.com/scl/fi/yq3s99mndgol6bea9uz00/png-transparent-65th-british-academy-film-awards-69th-british-academy-film-awards-mel-brooks-british-academy-of-film-and-television-arts-award-television-stone-carving-head.png?rlkey=dv6i59l5ivyzh900zlt8whvr6&st=nd77utz7&raw=1',
    },
    {
      'nome':
          'Video Game Hall of Fame (International Center for the History of Electronic Games)',
      'imagem':
          'https://www.dropbox.com/scl/fi/zpnbvmyvcofiy202uffjh/2019-Logo.webp?rlkey=e1c4ugniwrw60q7w7ko1k9esb&st=9m1k7wzv&raw=1',
    },
    {
      'nome': 'Golden Joystick Awards - Lifetime Achievement Award ',
      'imagem':
          'https://www.dropbox.com/scl/fi/z7ffvdx5olsrv10jup1yv/goldenjoystick1.jpg?rlkey=avj9rvr0tv18meo7pxn4w6d3a&st=oamiki2z&raw=1',
    },
    {
      'nome': 'AIAS Pioneer Award ',
      'imagem':
          'https://www.dropbox.com/scl/fi/apz7l3e9i5spacml8omxl/PioneerAward.jpg?rlkey=l8rf2hpmzlkhdt01yawinoqbs&st=hp48sr9t&raw=1',
    },
    {
      'nome': 'Academy of Interactive Arts and Sciences (AIAS) Hall of Fame',
      'imagem':
          'https://www.dropbox.com/scl/fi/v6950p0wb41xz22wjm2qq/1282440-aias1.jpg?rlkey=km9hsxhqczczg61ttfenivoux&st=sgopsrig&raw=1',
    },
  ];

  @override
  void initState() {
    super.initState();
    _startAutoSwitch();
  }

  void _startAutoSwitch() {
    Future.delayed(Duration(seconds: 5), () {
      if (mounted) {
        setState(() {
          currentIndex = (currentIndex + 2) % premios.length;
        });
        _startAutoSwitch();
      }
    });
  }

  void _restartApp() {
    Navigator.of(context).pushNamedAndRemoveUntil('/', (route) => false);
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        backgroundColor: Colors.grey[300],
        elevation: 0,
        leading: IconButton(
          icon: Icon(Icons.arrow_back, color: Colors.black),
          onPressed: () {
            Navigator.pop(context); // Volta para a tela anterior
          },
        ),
        title: Text(
          'Prêmios e Reconhecimentos',
          style: TextStyle(
            color: Colors.black,
            fontSize: 24,
            fontWeight: FontWeight.bold,
          ),
        ),
        actions: [
          IconButton(
            icon: Icon(Icons.restart_alt, color: Colors.black),
            onPressed: _restartApp,
          ),
        ],
      ),
      body: Container(
        color: Colors.brown[800],
        padding: EdgeInsets.all(16),
        child: Center(
          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Row(
                mainAxisAlignment: MainAxisAlignment.spaceEvenly,
                children: List.generate(2, (index) {
                  int premioIndex = (currentIndex + index) % premios.length;
                  return Column(
                    mainAxisSize: MainAxisSize.min,
                    children: [
                      Image.network(
                        premios[premioIndex]['imagem'],
                        width: 100,
                        height: 100,
                        fit: BoxFit.contain,
                      ),
                    ],
                  );
                }),
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```