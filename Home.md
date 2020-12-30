> This Wiki and discussion is used to stabilize things first before they are moved into the main repository.

# The License Archive

What is this all about?

Well, I observed, that some bytes of code can have more than 10000 times of it's size of Copyright information these days.
So even the smallest archive becomes bloated by things which are absolutely not neccessary (from a code's point of view).

People do not run around with the complete law library attached, so it is time to free code from the license bloat.

But, by law, you must state the liceses, right?  All of them, right?  And with modern software this can be trainloads of licenses.


## Example

Even the smallest Android App has several 100 MB of license information attached these days.
And most (if not all) licenses require, that you attach these licenses to your program somehow.

Why so many?  This is because Android is not one monolithic block of code.  It is made up of modules.
And those modules often include other modules, and this more modules again, and so on, ad nauseam.

It is quite an effort to register all these licenses correctly.  But you can do this.


## But wait, there is more

Licenses change.  From time to time some modules update their license.  So if you update something, license information might update, too.

In this case you need to update your application.  Which is not much of a problem for you.  But this creates some nontrivial problem to others, namely your users!

Think about your users.  Your users probably want to know what changed.  Perhaps because they have the right to know what changed.

But users are not doing regular updates.  And the Android Playstore (for example) does not allow ordinary users to install older versions of some App.

And this is, where the real trouble starts.  How to allow users to see what changed?


## License Archive

The way to handle this problem sounds easy on the first glance.  Just include all the historic license information and allow Users to run a diff.

But if you look at this more closely on a global scale, you will see, that this not really is a good solution, because this produces waste.
Wasted storage in your application.  Wasted storage in other applications doing the same, too.  And even more important:

Wasted precious storage on a Smartphone.  Just think about this for a minute:

- 1 MB of (partly historic) license information per App
- 100 Apps on a Smartphone.
- 1 billion Smartphones.

**A lot of waste.**

Wouldn't it be better to just have this information deduplicated?  1 MB somewhere kept safe instead?


## Reducing Effort

Maintaining all this license information, allowing Users to do a diff and so on is a nontrivial task.
Something which must be handled all the way long by each developer.

Hence handling this a common way could reduce this effort.  Effort for you developers, effort for curious Users, and this is also good for the license!


## `git` to the rescue

`git` is nearly ideal to allow to manage all this License Information trouble.

- Clone this repository to your account (you can change the name from `license.git` if you need that)
- On each `git` project create a `LICENSE/` folder
- Use this cloned repository as a submodule `LICENSE/.ARCHIVE/`
  - `git submodule add https://github.com/$GITHUBACCOUNT/license.git LICENSE/.ARCHIVE`
- The hunt for all the licenses for your project and use softlinks to `LICENSE/.ARCHIVE/` to add them into the LICENSE folder.
  - Be sure to include your own license into `LICENSE/` this way
  - On top level softlink your license from `LICENSE/` instead of copying it there.  Probably name it `LICENSE.md`.

Now you have:

- All the licenses in one place
- Including your license included

All is defined by just two things:

- A list of licenses along with their name, provided by all the softlinks
- One single SHA of the archive which denotes all the versions of the licenses in place

Softlinks change if the license change dramatically.

- Like modules jumping from GPLv2 to GPLv3.

The SHA changes if some other licenses need to be included or are updated.


## Distributed Knowlege

> What you read here is future use

Now the next step can be applied.  Files which are bundled together into some SHA is what's called a `tree` in `git`.

History of the `tree`s can be managed as commits on a branch.  This then goes naturally into your cloned license archive.

So everything you need for your application is:

- A branch on the license archive repo
- Which then includes all the licenses used of your application
- Neatly bundled into one single SHA commit in your application
- Which then can, completely, present the licenses
- Including all the historic variants, giving the user the opportunity to `diff`

As this all is handled from a `git` submodule, you do not even need to include the information into your application.
You can just link to all the information.  Easily and convenient.

That's how deduplication works.


## TODOs

- Create Android/iOS/Web application to conveniently present those branches to users
  - Each application needs to respect the GDPR
  - According to European Court of Justice the IP is personal data in Germany.  
    Hence the DSGVO forbids to send the IP to a 3rd party like GitHub to be used as a web service to present the licenses to Users.
    (Well, wrong.  You can use the IP if you completely and nonfaulty obey to the DSGVO in each and even the smallest bit.
     So you need to inform your users, that you use the IP, but you *must do this without using the IP*.
     AFAICS, websites cannot implement the DSGVO alone, because they need the IP before they inform you, which violates the DSGVO.)
- Create a practical way to include all those trees into the central repository
  - Else each dev needs to create their own variant of the License app
  - This is not much of a problem, but increases the effort on the side of the dev (even that devs only need one application for all other applications)
