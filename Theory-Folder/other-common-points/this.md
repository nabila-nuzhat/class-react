## this------------
# this : function
* - this: by default window/global object
* - this: if returned as a variable , function looses its this ???????
**function.apply(this.......)**
    - apply() doesn’t prevent this from being lost. It lets you set this yourself at the moment you call the function, so even if the function was detached from its object, you can hand the object back to it.

        What apply() is

        Function.prototype.apply(thisArg, argsArray)

        thisArg: any value. This becomes this inside the function.
        argsArray: an array (or array-like object) whose items are passed as the function’s arguments.
        Returns: whatever the function itself returns.
        It calls the function immediately.