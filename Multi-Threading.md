Multi-Threading is another very powerful tool we can use when programming. The basic concept behind this is to create a new *thread* that will run part of our code concurrently (at the same time) as another part of our code. This is possible because our new processors have multiple cores. These cores are like multiple processors, and if you have more than one processor, you can run multiple things at the same time.

To create and run threads in unity is rather simple, the difficult part is making sure the threads don't have what are called *race conditions*. Lets says for example your code is currently running two threads. Thread 1 comes up to a part of data in your code that Thread 2 was supposed to modifiy. The problem is Thread 1 got to that point BEFORE Thread 2 did and the object hasn't been modified the way it was supposed to be. This is just one example of a *Race Condition*. Below I'll be going over how to create threads, start threads, tell threads to wait, join threads, and how to create "Thread Safe" code. "Thread Safe" code is that which all *race conditions* have been accounted for and fixed.

To Start lets go with creating a thread in Unity the first thing you'll need to the *using* statement for theads

<pre><code>using System.Threading;

public class Test : MonoBehaviour
{
    void Start()
    {
        Thread threadOne = new Thread(CreateWorld); //Creates a new thread, it will run the CreateWorld() function
        threadOne.Start(); //Starts the new thread
    }
    
    public void CreateWorld()
    {
        //All the code needed to create a new game world
    }
}</code></pre>

The code above is now running on two threads. The *Main* thread is the default thread everything will run on if its not explicitly told to run on another thread, and *threadOne* which is running the *CreateWorld()* function. The problems with this have been stated above. Since our *Main* thread is still running, if it comes to a point that it needs an object the *CreateWorld()* hasn't created yet. Then we will have errors with our game. What you can do then is *join* the threads together, this will tell the *Main* thread to wait for *threadOne* to finish before moving on.

<pre><code>using System.Threading;

public class Test : MonoBehaviour
{
    void Start()
    {
        Thread threadOne = new Thread(CreateWorld); //Creates a new thread, it will run the CreateWorld() function
        threadOne.Start(); //Starts the new thread
        threadOne.Join(); //Joins theadOne with the current thread
    }
    
    public void CreateWorld()
    {
        //All the code needed to create a new game world
    }
}</code></pre>

Now again there are limitations to using Threading within Unity. For example since your *Main* thread is always your *CurrentThread* you can't join two generated threads. If you use the *Thread.Join()* command it will always tell the *Main* thread to wait on the specified thread. Some other limitations are that the Unity API is NOT Thread Safe. This means many aspects of things within Unity can ONLY be done on the *Main* thread. For example anything with MonoBehaviour isn't thread safe. So if you're using threads to generate a world like the example above. You would want to generate just the base data of the world, then move back into the *Main* thread and populate that data into the objects that you need it on. To fix the issue of not being able to join threads off the *Main* Thread you can create object locks. These are objects that go around blocks of code that needs to be protected. If you have multiple threads running, and threadOne comes to a Lock. It will check if it's currently "locked" or not. If it's unlocked, threadOne will enter that code block, and while it's in that code it "locks" it. It does this so that any other threads trying to access that same code will have to wait for it to be "unlocked" before that thread can move on. This is how you can make your code "Thread Safe". An example of creating locks is below.

<pre><code>using System.Threading;

public class Test : MonoBehaviour
{

    System.Object myLock; //Creates System.Object variable name myLock;
    Data dataOne; //Creates Data object
    Data dataTwo; //Creates Data object

    void Start()
    {
        myLock = new System.Object(); //Initialises the lock object
        dataOne = new Data(); //Initialises the data object;
        dataTwo = new Data();

        Thread threadOne = new Thread(FunctionOne); //Creates a new thread, it will run the FunctionOne() function
        threadOne.Start(); //Starts the new thread

        Thread threadTwo = new Thread(FunctionTwo); //Creates a new thread, it will run FunctionTwo
        threadTwo.Start(); //Starts threadTwo
    }
    
    public void FunctionOne()
    {
        lock (myLock)
        {
            dataOne.name = "Mike"
            dataOne.health = 100;
            dataOne.experience = 0;
        }
    }

    public void FunctionTwo()
    {
        lock (myLock)
        {
            dataTwo.name = dataOne.name;
            dataTwo.health = dataOne.health;
            dataTwo.experience = dataOne.experience; 
        }
    }
}</code></pre>

In the above code we have two threads *threadOne* and *threadTwo*. *threadOne* is running *FunctionOne* which is setting the values of the *dataOne* object. *threadTwo* is running *FunctionTwo* which is copying the data values from *dataOne* over to *dataTwo*. Now some key things to note. At the top of the class I create a *System.Object* named *myLock* then initialise it in the start. This is the object used for all lock checking by the threads. In both *FunctionOne* and *FunctionTwo* you'll notice the line *lock (myLock)* then a new set of { }. What this is doing is placing the sensitive code "inside" the thread lock. So it doesn't matter which thread gets to that code first. The first one to the code will lock it, and the other thread can't access it until it's been unlocked.

This is a very generic example and you can get more detailed with it. If you need a specific thread to reach a point before any other thread you can do checks such as

<pre><code>

if(Thread.CurrentThread.name == "NameOfThread")

</code></pre>

then if its not the thread you want you can tell the current thread to wait and it'll keep waiting until the desired thread has passed through that code block.
