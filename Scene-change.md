## Reference
Path to Example -> Project1/Tests/MichelTestSceneChange/

## Problem 1
In order to change between levels (rooms), we have to be able to change the scene programmatically.
## Solution 1
To enable a scene to be switched to, we need to add it in unity under File->Build Settings. Then it gets a number on its right. This number can be used to identify it to the method shown below. In the Example, we go to the scene with the id 1.
The real switch is done by this little code-snippet:<br/><br/>
`using UnityEngine;
using System.Collections;
using UnityEngine.SceneManagement;

public class change : MonoBehaviour {

	// Use this for initialization
	void Start () {
	
	}
	
	// Update is called once per frame
	void Update () {
		if (Input.GetKeyUp(KeyCode.A)){
			SceneManager.LoadScene(1);
		}
	}
}`

## Problem 2
There will be some global information (points, progress etc), which we will want to save and be able to read/change from all the scenes.
## Solution 2
We create A class with static variables where we store the global information. `public static bool info = true`.
Then, in the Start-Method of this class, we call `DontDestroyOnLoad(this);`, which prevents the information from being deleted on scene-change.
We can then access the data from every script using `GlobalStateManager.info`.