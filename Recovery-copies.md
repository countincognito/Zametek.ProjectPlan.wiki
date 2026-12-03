projectplan.net keeps a recovery copy of your plan while you work, so that an unexpected end of the application - a crash, a power cut, a forced restart - costs you at most a few minutes of the changes you had not yet saved. You do not have to do anything to switch it on: it is there from v0.11.0 onwards.

A recovery copy is not a save. It never changes your project file, and it is kept apart from your own files.

## When a Copy Is Written

While a plan has changes that you have not saved, the application writes a copy of it every 5 minutes. It only writes a new copy when something has changed since the last one, and you can carry on working while it does so.

If the application has to close because of an error that it could not handle, it also writes a copy at that moment, just before it ends.

## When a Copy Is Removed

In a normal session you will never see a recovery copy. The application removes it as soon as it is no longer needed:

* when you save the plan, or
* when you close the plan and choose to lose your changes.

A copy is only left behind when the application ends before either of those things happens.

## After an Unexpected End

The next time you start projectplan.net, it looks for a copy that an earlier run left. If it finds one, the `Recovery Copy` dialog tells you which plan the copy is of and when it was written, and gives you three choices:

* `Open` - open the copy and carry on from where you were. None of your files change yet: the plan opens with the name of the original, but it is not tied to that file. The first time you save, the application asks where to write, so your original file is only replaced if you choose it.
* `Not Now` - leave the copy where it is. The application asks again the next time it starts.
* `Delete` - remove the copy. Use this when you know you do not need those changes.

If more than one copy was left - for example because two windows of the application were open - the application asks about each of them in turn, the newest first. Once you open one, it asks about the others at the next start.

## Switching It Off

`Settings -> Keep a Recovery Copy` switches the 5-minute copies on and off. It is on by default, and the application remembers your choice.

With the setting off, the application no longer writes a copy every 5 minutes. It still writes one if it has to close because of an error.

## Where the Copies Are Kept

The copies are in the `recovery` folder, next to the application's settings and logs:

* Windows: `C:\Users\<you>\.zametek\projectplan.net\recovery`
* Linux and macOS: `~/.zametek/projectplan.net/recovery`

They are deliberately not kept next to your project files, so a project folder that you share or sync never receives a file that you did not create yourself.

Each copy is an ordinary project file. If you ever need to, you can open one directly with `File -> Open...`, or read it with `zpp`.

For more details see:

* [[Inputs|Inputs]]
* [[Layout|Layout]]
