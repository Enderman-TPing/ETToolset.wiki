# Overview
The `io.github.ettoolset.algorithms` package contains some commonly used algorithms.
## sorting
The `sorting` package under `algorithms` contains one class: Sorting<br/>
### Sorting
It contains 10 sorting methods, which are:
* Selection Sorting (`public static int[] selection(int[] args)`)
* Bubble Sorting(`public static int[] bubble(int[] args)`)
* Insertion Sorting(`public static int[] insertion(int []args)`)
* Quicksort(`public static int[] quicksort(int[] args)`)
* Counting Sorting(`public static int[] counting(int[] args)`)
* Radix Sorting(`public static int[] radix(int[] args)`)
* Merge Sorting(`public static int[] merge(int[] args)`)
* Heapsort(`public static int[] heapsort(int[] args)`)
* Bucket Sorting(`public static int[] bucket(int[] args)`)
* Shell Sorting(`public static int[] shell(int[] args)`)

<font size=3>For Example:</font>
```Java
import io.github.ettoolset.algorithms.sorting.Sorting;

public class Main {
    public static void main(String[] args){
        int[] array={3,5,1,4,2};
        array= Sorting.quicksort(array);
        for (int a:array){
            System.out.print(a+",");
        }
    }
}
```
Output:
```
1,2,3,4,5,
```
## tree
The `tree` package under `algorithms` contains one class: `Node` and one package: `trees`
### Node
Nodes are the basic elements of a tree. Each Node contains to parts: its value and its sons.<br/>
When constructing a Node instance, you need to call: 
```Java
Node node=new Node("the value of the node, the param type is Object");
```
And you can change the value by calling:
```Java
node.setValue(Object value);
```
And get the value by:
```Java
Object a=node.getValue();
```
To form a tree, you need to add children to Nodes:
```Java
node.addChildren(new Node("..."));//Not recommended because you'll probably use the "new Node()" inside it

Node newNode=new Node("...");
node.addChildren(newNode);
```
To get all the children, the `public Node[] getChildren()` will help.
### trees
The package consists of two classes: `Binary` `MultiTree` and one interface: `Tree`, and the classes are the implementations of the interface.
So we're not gonna talk much about the classes, but the interface.
#### Tree
Whether it is `Binary` or `MultiTree`, they all have:
* Default constructor with no params
* `public void setRoot(Object root)`(actually the param should be `Node`) So as to build a tree from the root `Node` that you've declared and set the children
* `public Object getRoot()` returns the root with all its info of a tree
* `public Object[] ergodic()` returns the traversal result of a tree. For multiTree, the result should be in preorder, while inorder is for Binary

Example Code:
```Java 
import io.github.ettoolset.algorithms.tree.Node;
import io.github.ettoolset.algorithms.tree.trees.MultiTree;
import io.github.ettoolset.algorithms.tree.trees.Tree;

import java.util.Date;

public class Main {
    public static void main(String[] args){
        Node node=new Node(new Date(System.currentTimeMillis()).getTime());
        Node one=new Node(1);
        Node two=new Node(2);
        Node A=new Node("A");
        Node B=new Node("B");
        node.addChildren(one);
        node.addChildren(two);
        one.addChildren(A);
        one.addChildren(B);
        Tree tree=new MultiTree();
        tree.setRoot(node);
        Object[] i= tree.ergodic();
        for (Object k:i){
            System.out.print(k+",");
        }
    }
}
```