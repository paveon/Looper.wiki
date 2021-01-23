# About
[**Looper**](https://github.com/paveon/looper) is a [**Facebook Infer**](https://fbinfer.com/) analyzer plugin focusing on performance analysis of C/C++ programs. Looper computes a sound symbolic upper-bound estimate on the number of iterations for each program loop and supports amortized complexity analysis. This allows Looper to compute a single symbolic upper-bound on the complexity (which stems from the execution of loops in a program) of each individual function/method in terms of its parameters.

The following example demonstrates the current capabilities of our analyzer to perform amortized complexity analysis:
```
void xnu(unsigned len) {
    int beg = 0;
    int end = 0;
    int i = 0;
    while(i < len) {
        i++;
        if (?)
            end = i;
        if (?) {
            int k = beg;
            while (k < end) {
                k++;
            }
            end = i;
            beg = end;
        } 
        else if(?) {
            end = i;
            beg = end;
        }
    }
}
```
Our analyser is able to infer the precise bound of `2*len`

## Background
Looper is based on an existing intra-procedural tool for automated complexity
analysis for imperative programs called [**Loopus**](https://forsyte.at/software/loopus/page/11/).
The original tool developed
new algorithms for complexity analysis based on the so-called difference constraint
program (DCP) abstraction, which is able to model amortized complexity problems naturally.
Our analyzer plugin re-implements the core algorithms of Loopus and strives
for a more scalable, incremental, and _soon-to-be_ **inter-procedural** analysis with
the help of the Facebook Infer framework.

More details regarding the DCP abstraction and the core algorithms of **Loopus**
can be found in the **Related papers** section.

## Work In Progress
Our analyzer plugin re-implements the core algorithms of Loopus within
the Facebook Infer framework. Though Looper is not yet inter-procedural,
it is conceived to be inter-procedural, allowing for more scalable and
incremental analysis as is usual in Infer. The first inter-procedural
version is to appear soon.

# Installation
[**INSTALL.md**](https://github.com/paveon/looper/blob/looper-develop/INSTALL.md)- all the
information necessary to get Infer (including [Looper](https://github.com/paveon/looper)) up and running.

# Usage
Use `infer` or `infer --looper-only` (to run only **Looper**) to analyze the input C/C++ programs
and output the symbolic total cost estimate to the standard output. For more information on
how to use Infer, please use `infer --help` or refer to the [**Facebook Infer**](https://fbinfer.com/) website.

## Usage example
`infer --looper-only -- gcc -c main.c`

# Contact
* **Ondřej Pavela** <[xpavel34@stud.fit.vutbr.cz](mailto:xpavel34@stud.fit.vutbr.cz)>
* [**Tomáš Vojnar**](http://www.fit.vutbr.cz/~vojnar/) <[vojnar@fit.vutbr.cz](mailto:vojnar@fit.vutbr.cz)>
* [**Adam Rogalewicz**](https://www.fit.vutbr.cz/~rogalew/) <[rogalew@fit.vutbr.cz](mailto:rogalew@fit.vutbr.cz)>
* [**Tomáš Fiedor**](http://www.fit.vutbr.cz/~ifiedortom/) <[ifiedortom@fit.vutbr.cz](mailto:ifiedortom@fit.vutbr.cz)>

# Related Papers
1. PAVELA, Ondřej. [Static Analysis Using Facebook Infer Focused on Performance Analysis](https://dspace.vutbr.cz/bitstream/handle/11012/180232/final-thesis.pdf). Brno, 2019. Bachelor’s thesis. Brno University of Technology, Faculty of Information Technology. Supervisor Doc. Mgr. Adam Rogalewicz, Ph.D.
2. Harmim, D.; Marcin, V.; Ondřej, P.: [Scalable Static Analysis Using Facebook Infer](http://excel.fit.vutbr.cz/submissions/2019/059/59.pdf). In Proc. of Excel@FIT’19. Brno, Czech Republic. 2019.
3. SINN, Moritz: [Automated Complexity Analysis for Imperative Programs](https://publik.tuwien.ac.at/files/publik_257756.pdf). Ph.D. Thesis. Vienna University of Technology. 2016.

# License
Looper is [MIT-licensed](https://github.com/paveon/looper/blob/looper-develop/LICENSE).

# Major Versions
* The initial version 1.0 of Looper created within the ECSEL project AQUAS
is available at: https://github.com/paveon/paveon.github.io/raw/master/Looper-v1.0.0.zip
* The current version is available through the GitHub repository: https://github.com/paveon/Looper

# Acknowledgements
Development of this tool has been supported by the Arrowhead Tools project (https://www.arrowhead.eu/arrowheadtools). This project has received funding from the Electronic Component Systems for European Leadership Joint Undertaking under grant agreement No 826452. This Joint Undertaking receives support from the European Union’s Horizon 2020 research and innovation programme and multiple EU countries, including the Czech Republic.

Development of this tool has been supported by the AQUAS project (Aggregated Quality Assurance for Systems, [https://aquas-project.eu](https://aquas-project.eu)). This project has received funding from the Electronic Component Systems for European Leadership Joint Undertaking under grant agreement No 737475. This Joint Undertaking receives support from the European Union’s Horizon 2020 research and innovation programme and Spain, France, United Kingdom, Austria, Italy, Czech Republic, Germany.

This tool as well as the information provided on this web page reflects only the author’s view and ECSEL JU is not responsible for any use that may be made of the information it contains.

<p align="center"><img width=250px src="https://camo.githubusercontent.com/8c67989e25a970dca0209e1f2d960d202e156d81/68747470733a2f2f6575726f70612e65752f6575726f7065616e2d756e696f6e2f73697465732f6575726f706165752f66696c65732f636f6e746163745f64657461696c5f6c6f676f732f656373656c5f6a6f696e745f756e64657274616b696e672e6a7067">
</p>
<p align="center"><img width=250px src="https://camo.githubusercontent.com/abd492fb600db288989425b6b0c0f93edd7435ee/68747470733a2f2f6575726f70612e65752f6575726f7065616e2d756e696f6e2f73697465732f6575726f706165752f66696c65732f646f63732f626f64792f666c61675f79656c6c6f775f6c6f772e6a7067">
</p>
<p align="center">This project is co-funded by the European Union</p>