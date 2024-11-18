# Imagens e explicações do Protótipo

## Tela de Carregamento

![NB-0](https://github.com/user-attachments/assets/68004381-dea7-42f0-ba75-7db7cd3b72b4)

### **Finalidade da Tela:** 
Apresentar uma mensagem temporária sobre o Nolan Bushnell
## Widgets Utilizados:
### **Imagem Principal:**
- Widget: Image.asset ou Image.network
- Classe/Atributo: src, width, height.
### **Texto do Título:** "Nolan Bushnell"
- Widget: Text
- Classe/Atributo: style, textAlign.
### **Texto de Subtítulo:** "Fundador da Atari e Chuck E. Cheese's"
- Widget: Text
- Classe/Atributo: style, textAlign.
### **Logos (Atari e Chuck E. Cheese's):**
- Widget: Image.asset
- Classe/Atributo: src, width, height.
### **Temporizador:**
- Widget: FutureBuilder ou Timer
- Classe/Atributo: duration, onComplete  

***
## Tela Biografia

![NB-0 5](https://github.com/user-attachments/assets/3159f048-c24c-4582-80ea-b92d0539a5e7)

### **Finalidade da Tela:** 
Exibir informações biográficas sobre Nolan Bushnell em duas seções, com imagens e textos descritivos.

## Widgets Utilizados:
### Container principal (Scaffold): 
- Base da tela.
### AppBar:
- Exibe o título da página ("Biografia").
### Column:
- Organiza os blocos de conteúdo (imagens e textos) de forma vertical.
### Row:
- Contém a imagem e o texto associados.
### Image:
- Para exibir a foto de Nolan Bushnell (imagem 1 e imagem 2).
### Expanded:
- Para ajustar as imagens dentro da linha e manter responsividade.
### Text: 
- Para exibir as informações biográficas, utilizando dados dinâmicos.

***
## Tela Atari

![NB-1](https://github.com/user-attachments/assets/196c51ea-1c76-46ac-a761-d4d2215e9fc7)


### **Finalidade da Tela:**
Apresentar a história da Atari, destacando eventos importantes
## Widgets Utilizados:
### AppBar com anos trabalhados na Atari:
- Widget: AppBar
- Classe/Atributo: leading (para adicionar o botão de seta).
- Função: Navigator.pop() para voltar à tela anterior.
### Logo da Atari como Botão:
- Widget: GestureDetector envolvendo um Image.asset ou network.
- Classe/Atributo: onTap (para redirecionar o usuário para o site).
### Texto de Destaques do Ano: "1º Processo de games da história"
- Widget: Text
- Classe/Atributo: style, textAlign.
### Imagens dos Eventos:
- Widget: Image.asset ou Image.network
- Classe/Atributo: src, width, height.
### Conteúdo Principal:
- Widget: Column ou ListView
- Classe/Atributo: children (para a lista de textos e imagens).

***
## Tela Chuck E. Cheese's

![NB-2](https://github.com/user-attachments/assets/8b07d50e-e745-4a98-96d6-814c780b6533)

### Finalidade da Tela: 
Mostrar a evolução da franquia Chuck E. Cheese, com imagens e uma referência ao jogo Five Nights at Freddy's.

## Container principal (Scaffold): 
- Base da tela.
## AppBar: 
- Exibe o título com as datas "1977" e "1984".
## Column:
- Organiza os elementos verticais.
## Row: 
- Para organizar as imagens lado a lado.
## Image: 
- Exibe as imagens da evolução da franquia.
## Text: 
- Descrição abaixo das imagens, com relação ao Five Nights at Freddy's.
## Logo da restaurante como Botão:
- Widget: GestureDetector envolvendo um Image.asset ou network.
- Classe/Atributo: onTap (para redirecionar o usuário para o site).

***
## Tela Empresas
![NB-3](https://github.com/user-attachments/assets/de3ac434-5a13-4898-b84e-fdf18d4dcaa6)

## Finalidade da Tela: 
Mostrar as empresas em que Nolan Bushnell trabalhou ou fundou, como AMPEX e Catalyst.

## Estrutura dos Widgets:
### AppBar: 
- Exibe o título "Empresas".
### GridView:
- Usado para dispor os logotipos das empresas e seus detalhes em formato de grade.
### Image:
- Para exibir o logotipo da empresa.
### Text:
- Para listar os detalhes da empresa (nome, descrição).

***
## Tela Prêmios e Reconhecimentos
![NB-4](https://github.com/user-attachments/assets/b3bf1c01-b9d3-42b1-9e5c-90577dd2b2f0)

### Finalidade da Tela:
Exibir prêmios e reconhecimentos de forma dinâmica, com a troca automática entre eles.

## Widgets Utilizados:

## AppBar:
- Widget: AppBar
- Classe/Atributo: title, actions, leading.
## Ícones de Navegação:
- Widget: IconButton
- Classe/Atributo: icon, onPressed.
## Texto Título: "Prêmios e Reconhecimentos"
- Widget: Text
- Classe/Atributo: style, textAlign.
## PageView (para rotação automática de prêmios):
- Widget: PageView.builder
- Classe/Atributo:
- controller: Usado para controlar qual página está visível.
- itemCount: Número de prêmios disponíveis.
- itemBuilder: Constrói a página para cada prêmio.
## Temporizador para Troca Automática:
- Widget: Timer.periodic ou Future.delayed
- Método para disparar a mudança de páginas a cada intervalo de tempo.
## Prêmio Individual: Cada prêmio exibido será uma combinação de:
- Imagem do Prêmio: Image.asset ou Image.network
- Classe/Atributo: src, width, height.
- Texto Descritivo do Prêmio: Text
- Classe/Atributo: style, textAlign.

# Vídeo de Demonstração
https://github.com/user-attachments/assets/919989ef-bdf1-4d16-8fdd-7a9f9c4510d7

