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
* **Ondřej Pavela** <xpavel34@stud.fit.vutbr.cz>
* [**Tomáš Vojnar**](http://www.fit.vutbr.cz/~vojnar/) <vojnar@fit.vutbr.cz>
* [**Adam Rogalewicz**](https://www.fit.vutbr.cz/~rogalew/) <rogalew@fit.vutbr.cz>
* [**Tomáš Fiedor**](http://www.fit.vutbr.cz/~ifiedortom/) <[ifiedortom@fit.vutbr.cz](mailto:ifiedortom@fit.vutbr.cz)>