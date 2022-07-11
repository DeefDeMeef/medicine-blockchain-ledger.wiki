# User Permissions

A strength of Fabric is that users can only access their own functions. This way you can create a network where one user has more rights than another or protect it with this.

In our application I tried to make sure that only doctors could prescribe a prescription in the following way:

```js
    if (!id === this.isDoctor(identity) && !this.isAdmin(identity)) {
      throw new Error(
        `Only doctors and admin can create a prescription`
      );
    }
```

But for some reason, this did not work the way I wanted it to, so I always got the error that a doctor was not a doctor when that was his role. Due to start-up problems and a team falling apart, I didn't have time to make any more. But I did do the research on how it should be.
This is the function isDoctor():

```js
 isDoctor(identity) {
    return identity.assertAttributeValue("role", "Doctor");
  }
```

If you know what I am doing wrong, I would like to know because I have spent a lot of time trying to make it work.