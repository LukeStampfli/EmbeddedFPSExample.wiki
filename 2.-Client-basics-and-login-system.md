We will start by implementing functionality to connect to a server and send a simple login request.

- In the client project create a "GlobalManager" script in the Scripts folder.
- In the main scene Create an empty Gameobject and name it "GlobalScripts"
- Add a UnityClient component to that GameObject (you need to search for just "client" when adding the component)
- Set the values of the UnityClient like this:\
![](https://i.imgur.com/gxPD6tI.png)\
**Important:** Set Auto connect to false we will connect in the GlobalManager!

- Now we will implement the GlobalManager. First of all add the GlobalManager as a component to the GlobalScripts gameobject. Then open the GlobalManager in your favorite IDE or editor (Mine is Rider)\
We want the GlobalManager to be globally accessible and present in all scenes so we add the following code:
```c#
using System;
using System.Net;
using DarkRift;
using DarkRift.Client.Unity;
using UnityEngine;

[RequireComponent(typeof(UnityClient))]
public class GlobalManager : MonoBehaviour
{
    public static GlobalManager Instance;

    void Awake()
    {
        if (Instance != null)
        {
            Destroy(gameObject);
            return;
        }

        Instance = this;
        DontDestroyOnLoad(this);
    }

}
```

This allows us to access GlobalManager from any script by calling GlobalManager.Instance, it will also keep the gameobject where GlobalManager is attached to loaded when we swap it.

Now we can move on to connecting to the server, We will need to introduce some variables for that.
Add the following to the GlobalManager script:
```c#
   [Header("Variables")]
   public string IpAdress;
   public int Port;

   [Header("References")]
   public UnityClient Client;
```
And also the following connection code:
```c#
    void Start()
    {
       Client.ConnectInBackground(IPAddress.Parse(IpAdress),Port, IPVersion.IPv4, ConnectCallback); 
    }

    private void ConnectCallback(Exception exception)
    {
        if (Client.Connected)
        {
            //here we will add login code later
        }
        else
        {
            Start();
        }
    }
```

This maybe needs a little bit of an explanation. There are two ways to connect to a Darkrift server Connect() and ConnectInBackGround() and Connect().
- Connect() will connect to the server and freeze everything until its connected or failed the connect so you can run code immediately after to check if the connection worked.
- ConnectInBackGround() connects asynchronously to the server so your code will continue to run and players won't experience a screen freeze. It will invoke the void function with a Exeception paramter as soon as it connected or when the connection fails.

In our case here we ConnectInBackGround and if it fails we will just call it again by calling Start();

Now lets create a simple login interface.
We will only use a username in our login system to keep it simple.
- Create a "LoginManager" script in the Scripts folder
- Create a "LoginManager" GameObject in the Main scene.
- Add the LoginManager as a component to the LoginManager Gameobject.
- Create a Canvas and add a Window(UI Image) and then add a Button and a InputField to the window, your scene should look now like this:\
![](https://i.imgur.com/zgiTrVo.png)

Now open the LoginManager and again create a static reference and some references to the login elements
```c#
    public static LoginManager Instance;

    [Header("References")]
    public GameObject LoginWindow;
    public InputField NameInput;
    public Button SubmitLoginButton;

    void Awake()
    {
        Instance = this;
    }
```

It would be nice if the login window only appeared once we connected to the server so lets hide it:
```c#
    void Start()
    {
        LoginWindow.SetActive(false);
    }
```

And create a function to activate it: 
```c#
    public void StartLoginProcess()
    {
        LoginWindow.SetActive(true);
    }
```

And in the GlobalManager call the function once the client is connected:
```c#
    if (Client.Connected)
    {
        LoginManager.Instance.StartLoginProcess();
    }
    else
    {
        Start();
    }
```
```diff
- This isn't really nice code it's often better to keep systems like a GlobalManager and a LoginManager completly split from each other and create a static event that gets invoked once the connection is established.
```

