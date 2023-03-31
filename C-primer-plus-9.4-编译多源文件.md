# C primer plus 9.4 编译多源文件

***
> [编译](https://baike.baidu.com/item/%E7%BC%96%E8%AF%91?fromModule=lemma_inlink)(compilation , compile) 
* 1、利用[编译程序](https://baike.baidu.com/item/%E7%BC%96%E8%AF%91%E7%A8%8B%E5%BA%8F/8290180?fromModule=lemma_inlink)从源语言编写的[源程序](https://baike.baidu.com/item/%E6%BA%90%E7%A8%8B%E5%BA%8F/9752646?fromModule=lemma_inlink)产生[目标程序](https://baike.baidu.com/item/%E7%9B%AE%E6%A0%87%E7%A8%8B%E5%BA%8F/8082041?fromModule=lemma_inlink)的过程。 
* 2、用[编译程序](https://baike.baidu.com/item/%E7%BC%96%E8%AF%91%E7%A8%8B%E5%BA%8F/8290180?fromModule=lemma_inlink)产生[目标程序](https://baike.baidu.com/item/%E7%9B%AE%E6%A0%87%E7%A8%8B%E5%BA%8F/8082041?fromModule=lemma_inlink)的动作。 
* 编译就是把高级语言变成计算机可以识别的2进制语言，计算机只认识1和0，[编译程序](https://baike.baidu.com/item/%E7%BC%96%E8%AF%91%E7%A8%8B%E5%BA%8F/8290180?fromModule=lemma_inlink)把人们熟悉的语言换成2进制的。 [编译程序](https://baike.baidu.com/item/%E7%BC%96%E8%AF%91%E7%A8%8B%E5%BA%8F/8290180?fromModule=lemma_inlink)把一个[源程序](https://baike.baidu.com/item/%E6%BA%90%E7%A8%8B%E5%BA%8F/9752646?fromModule=lemma_inlink)翻译成[目标程序](https://baike.baidu.com/item/%E7%9B%AE%E6%A0%87%E7%A8%8B%E5%BA%8F/8082041?fromModule=lemma_inlink)的工作过程分为**五个阶段**：
* [词法分析](https://baike.baidu.com/item/%E8%AF%8D%E6%B3%95%E5%88%86%E6%9E%90/8853461?fromModule=lemma_inlink)；
* [语法分析](https://baike.baidu.com/item/%E8%AF%AD%E6%B3%95%E5%88%86%E6%9E%90/8853407?fromModule=lemma_inlink)；
* 语义检查和[中间代码生成](https://baike.baidu.com/item/%E4%B8%AD%E9%97%B4%E4%BB%A3%E7%A0%81%E7%94%9F%E6%88%90/8853318?fromModule=lemma_inlink)；
* [代码优化](https://baike.baidu.com/item/%E4%BB%A3%E7%A0%81%E4%BC%98%E5%8C%96/571727?fromModule=lemma_inlink)；
* [目标代码](https://baike.baidu.com/item/%E7%9B%AE%E6%A0%87%E4%BB%A3%E7%A0%81/9407934?fromModule=lemma_inlink)生成。
* 主要是进行[词法分析](https://baike.baidu.com/item/%E8%AF%8D%E6%B3%95%E5%88%86%E6%9E%90/8853461?fromModule=lemma_inlink)和[语法分析](https://baike.baidu.com/item/%E8%AF%AD%E6%B3%95%E5%88%86%E6%9E%90/8853407?fromModule=lemma_inlink)，又称为[源程序](https://baike.baidu.com/item/%E6%BA%90%E7%A8%8B%E5%BA%8F?fromModule=lemma_inlink)分析，分析过程中发现有语法错误，给出提示信息。
编译语言是一种以[编译器](https://baike.baidu.com/item/%E7%BC%96%E8%AF%91%E5%99%A8/8853067?fromModule=lemma_inlink)来实现的[编程语言](https://baike.baidu.com/item/%E7%BC%96%E7%A8%8B%E8%AF%AD%E8%A8%80/9845131?fromModule=lemma_inlink)。它不像[直译语言](https://baike.baidu.com/item/%E7%9B%B4%E8%AF%91%E8%AF%AD%E8%A8%80/13827258?fromModule=lemma_inlink)一样，由解释器将[代码](https://baike.baidu.com/item/%E4%BB%A3%E7%A0%81/86048?fromModule=lemma_inlink)一句一句运行，而是以编译器，先将代码编译为[机器码](https://baike.baidu.com/item/%E6%9C%BA%E5%99%A8%E7%A0%81/86125?fromModule=lemma_inlink)，再加以运行。理论上，任何编程语言都可以是编译式，或直译式的。它们之间的区别，仅与程序的应用有关。

***

* 源语言：我们最开始编写的程序代码，就是我们现在大多数学习的计算机语言，所以它对应的程序被称为源程序。这里百度百科有一句话“源语言是可以引导出另一种语言的语言。”源程序——————编译————>目标程序（这里还需要提一下，课本上会说到，源程序就是用高级语言编写的程序，而C语言及其以后的语言都属于高级语言）
* 编译程序：其本质还是一种程序，它得做用的是将我们写的源程序翻译成目标程序，翻译成计算机能看懂得二进制文件，实际上在计算机内，只存在两种文件，一种是二进制文件，另一种是文本文件。





***

> 先进入9.4再说，既然本章介绍了函数，这一重要概念，那我们就应该学会使用函数，通常使用函数得最好方法就是，将其放在一个文件里面，但是当你想要调用得时候，必须声明函数原型，我们不可避免地会在执行的该函数之前告诉编译器，有这么一个函数可能会使用。这样就大大增加了我们得效率。那有什么办法能让我们，不用每次用函数，尤其是要使用多个函数时，重复声明函数原型呢？想想最开始学的时候是不是我们在写第一个程序时，大家已经形成肌肉记忆似的会使用#include<stdio.h>这么一个文件，为什么要写这个，因为我们需要调用printf这个函数，那为什么加了这个<stdio.h>就可以用printf这个函数了呢？这不就是函数声明吗？这不就是每次你一运行就告诉编译器，这个文件里面有函数，你先去编译那些函数，我待会可能会用，这就是头文件的中要性。（可惜我的基础太差了，还要写这些东西，想想以前学的，简直什么都不是，最基础的东西，往往最重要，我们很多人只是听这句话，并没有实践这句话，上面这些东西，没有一个人不知道，但是没有一个人能清楚的讲出来，可能让你专注的学习这一个知识，你会学的很好。但是我们要的是一个系统，不是诸多孤立的点。当投入一个巨大项目时，诸多问题即将体现）所以使用多个函数最简单的方法就是将其放在一个文件里面，然后像编译只有一个函数文件一样，编译该文件就好了。（这里有一个诸多编译系统对于编译文件的不同介绍，重点就是我们得学会基础的命令行知识，不管是Windows的power shell，还是bash 。最起码你得知道在我们的GUI图形用户下面是命令行那样的东西。具体的东西，我会在操作系统中介绍）。
> 9.4.5 前面说了我们会将多个函数放在一个文件里面，但是这个文件不是随意的，想想像<stdio.h>这样的文件我们叫什么**头文件**，为什么，放在最前面嘛，你管他叫什么，就叫头文件，<什么什么.h>,这样式的。同理，C标准库可以这么搞一个<stdio.h>出来，我们照样可以。（我会从书上摘录一些话写在文档里面，不能太个性化，毕竟我以后还要看）。**[C预处理器，符号常量](https://github.com/YoYoloone/C-C---primer-plus/wiki/C%E9%A2%84%E5%A4%84%E7%90%86%E5%AE%9A%E4%B9%89%E7%AC%A6--%E5%B8%B8%E9%87%8F-%E5%8F%98%E9%87%8F-const-%E5%85%B3%E9%94%AE%E5%AD%97)**，C程序经常使用预处理器指令定义符号常量。