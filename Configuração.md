> 


## **CONFIGURAÇÃO PARA O DESENVOLVIMENTO LOCAL**

Instale o Angular QuickStart Seed para um desenvolvimento mais rápido e eficiente em sua máquina 

### Configurar um ambiente de desenvolvimento local

O exemplo [QuickStart live-coding](https://embed.plnkr.co/?show=preview&show=app/app.component.ts) é um playground angular, não é onde você vai desenvolver uma aplicação real. Você deve desenvolver localmente em sua própria máquina ... e é também como pensamos que você deve aprender Angular.

Configurar um novo projeto em sua máquina é rápido e fácil com o QuickStart Seed, mantida em [github](https://github.com/angular/quickstart).

Certifique-se de ter [node e npm instalado](https://angular.io/docs/ts/latest/guide/setup.html#!#install-prerequisites). Então ...

1. Crie uma pasta de projeto (você pode chamá-la quickstart e renomeá-la mais tarde). 
2. Clone ou faça o download do QuickStart Seed na pasta do projeto. 
3. Instale pacotes npm(**npm install**). 
4. Executar **npm start** para iniciar o aplicativo de exemplo.

#### Clone

Execute as etapas *clone-to-launch* com estes comandos de terminal.

```bash
git clone https://github.com/angular/quickstart.git quickstart

cd quickstart

npm install

npm start
```

### O que há na QuickStart Seed?

O QuickStart Seed contém o mesmo aplicativo que o QuickStart playground e ainda tem seu próprio playground que acomoda o desenvolvimento de exemplos mais ricos em um ambiente de *live coding*.

Mas o verdadeiro propósito é fornecer uma base sólida para o desenvolvimento local. Conseqüentemente, há muitos mais arquivos na pasta de projeto em sua máquina.

Concentre-se nos seguintes três arquivos TypeScript (.ts) na pasta /app.

**app.component.ts**

```js
import { Component } from '@angular/core';

@Component({
  selector: 'my-app',
  template: `<h1>Hello {{name}}</h1>`
})

export class AppComponent { name = 'Angular'; }
```

**app.module.ts**

```js
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
import { AppComponent }  from './app.component';

@NgModule({
  imports:      [ BrowserModule ],
  declarations: [ AppComponent ],
  bootstrap:    [ AppComponent ]
})

export class AppModule { }

```

**main.ts**

```js

import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule }              from './app.module';

platformBrowserDynamic().bootstrapModule(AppModule);

```

Todos os guias e livros de receitas têm pelo menos esses arquivos principais. Cada arquivo tem um propósito distinto e evolui de forma independente à medida que a aplicação cresce.


Arquivo | Objetivo
------------------------ | ------
 `app.component.ts`    | Define o mesmo AppComponent como aquele no playground do QuickStart. É o componente        raiz do que se tornará uma árvore de componentes aninhados à medida que a aplicação evolui.
 `app.module.ts`       | Define AppModule, o módulo raiz que informa ao Angular como montar o aplicativo. Agora ele declara somente o AppComponent. Logo haverá mais componentes para declarar.
 `main.ts`             | Compila o aplicativo com o compilador JiT e inicia o aplicativo para ser executado no navegador. Essa é uma escolha razoável para o desenvolvimento da maioria dos projetos e é a única opção viável para uma amostra rodando em um ambiente de codificação ao vivo como Plunker. Você aprenderá sobre as opções alternativas de compilação e implantação mais adiante na documentação.











