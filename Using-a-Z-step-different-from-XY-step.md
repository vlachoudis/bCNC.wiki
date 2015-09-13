# New interface

You have to insert one line:

**bCNC.ini** under `[Control]` you have to add only this line `zstep = 1.0`.

# Old Interface
For doing this you have to modify two file:

**bCNC.ini** adding in the [Control] a zstep line as follow:

    [Control]
    step = 1
    wcs = 54
    zstep = 1

in **bCNC.py** you have to do two modification:

### 1

Uncomment the lines:

		# -- Addition --
		col = 0
		self.zstep = tkExtra.Combobox(lframe, width=1, background="White")
		self.zstep.grid(row=row, column=col, columnspan=1, sticky=EW)
		self.zstep.set(Utils.config.get("Control","zstep"))
		self.zstep.fill(["0.001",
				"0.005",
				"0.01",
				"0.05",
				"0.1",
				"0.5",
				"1",
				"5",
				"10"])
		tkExtra.Balloon.set(self.zstep, "Step for Z move operation")
		self.widgets.append(self.zstep)
		# -- end addition --

Note: Do not uncomment the lines:

    #		col = 0
    #		b = Button(lframe, text=Unicode.LARGE_CIRCLE,
    #					width=width, height=height)
    #		b.grid(row=row, column=col, sticky=EW)
    #		tkExtra.Balloon.set(b, "Move to Z0")
    #		self.widgets.append(b)

as they are for a different feature (adding a "Z0" button) that use the same space of the zstep listbox.
If you need both you can use a user button for the Z0 feature. 


### 2

Modify the functions, `moveZup` and `moveZdown` as follows:

        def moveZup(self, event=None):
            if event is not None and not self.acceptKey(): return
            self.sendGrbl("G91G0Z%s\nG90\n"%(self.zstep.get()))
        
        def moveZdown(self, event=None):
            if event is not None and not self.acceptKey(): return
            self.sendGrbl("G91G0Z-%s\nG90\n"%(self.zstep.get()))

It's only a matter to add a z in front of the `self.step.get()` call.

Bye

_**Onekk**_
