There is one very important issue that everyone who is involved in the development of Backyard Monsters Refitted should be aware of when using the **[JPEXS Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler)** for decompiling and patching the binary:

Using JPEXS, there are some files throughout the codebase, that when edited (even without making any changes) and saved, can cause the decompiler to become unstable, detach and throw unexpected errors such as:

> A stack underflow occurred

> The ABC data is corrupted
<br>

You will know if you encountered an issue like this if an error popup window appears without the game appearing in the background and/or the game shows a white blank screen after dismissing the error.

### Solution and failsafe:

Although it is not entirely clear what can cause this behavior, it has been observed that the issue can be persistent in files that have more than one parent class e.g.

```actionscript
public class Class1 () {
  // Does something
}

public class Class2 () {
  // Does something
}
```
<br>

In order to solve this, simply move the class at the bottom of the file into its own file or package, and call it from there. This solution has worked for most cases, but it is not a guarantee in all scenarios; please contact a member of the team if the issue persists.

As a failsafe, we also highly recommend to have a local backup of the SWF as you work on it, so that you can rollback to it if anything unexpected happens. An example of this can be seen here:

![stable](https://i.imgur.com/AaK1OyK.png)   