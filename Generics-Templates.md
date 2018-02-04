Generics and templates are a great way to generalise your code. This allows you to create functions, classes, and structs that can take in any data type as a parameter, instead of specifying the data type coming in. Plenty of libraries we use within Unity and other development platforms use Generics in their coding. If you look at Unity's *GetComponent()* function. You can pass in any class that's a component and it will return that as an object for you. This is what generics can do for you code. A simple example of using generics can be a swap function.

<pre><code>public void Swap(int x, int y)
{
    int temp;
    temp = x;
    x = y;
    y = temp;
}

public void Swap<T>(ref T x, ref T y)
{
    T temp;
    temp = x;
    x = y;
    y = temp;
}
</code></pre>

The first example is how most people would think to write a swap function when first starting out. The problem with this is if you want to swap a float. You would have to create an overloaded function of Swap to handle floats. Then do the same thing for every other data type you want to swap. The second *Swap()* function is a generic function. In the parameter list you'll notice the *ref T x* and *ref T y*. The *ref* keyword is C#'s way of creating a reference object. The *T* and *x* are placeholder variables and can be named anything you want although *T* is pretty standard for Type. The T will become the same Type as whatever type is passed into the function. So if you pass and int *T* becomes int. If you pass a custom class of *MyPlayerController*, *T* will become *MyPlayerController*. This allows you to write one function that works for any data type.

Then to call the function you just the function and specify the data type as you call it.

<pre><code>
Swap<int>(ref one, ref two); //Swaps integers
Swap<string>(ref strOne, ref strTwo); //Swaps String
Swap<MyPlayerController>(ref controlOne, ref controlTwo) //Swaps custom Player Controller class
</code></pre>

You can also create classes to be Generic a short example is as follows.

<pre><code>
public class MySampleClass<T> 
{
    public T id;
}

public MySampleClass<int> example1; // T becomes type int and id is an integer
public MySampleCalss<CustomPlayerControll> example2; //T becomes type CustomPlayerController and id holds a 
                                                     //CustomPlayerController object;

</code></pre>

There are many valuable uses of templates and generics, the biggest one being it makes your code more flexible. This also allows you to re-use code easier as it's not bound by specific data types.