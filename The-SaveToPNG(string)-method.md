## About
This method extends [Texture2D](https://docs.unity3d.com/ScriptReference/Texture2D.html).

This method saves a texture as a PNG file.

This method requires a path string.

## Example
```c#
// This script saves a sprite as PNG.

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using NUDev.PlusSharp;

public class SaveSpriteAsPNG : MonoBehaviour {

    public Sprite sprite;

    // Update is called once per frame
    void Update () {
        if (Input.GetKeyDown(KeyCode.S))
        {
            StartCoroutine(Capture());
        }
    }

    IEnumerator Capture()
    {
        yield return new WaitForEndOfFrame();
        Texture2D spr = sprite.texture;
        spr.SaveToPNG(Application.persistentDataPath + "/mySprite.png");
    }
}

```