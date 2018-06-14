Hey !

You just installed Ruby & Gosu and want to use Neogame ? There you are at the right place !<br />
So, let's get started. Once you've installed everything, copy in a folder of your choice ```neogame_x_x.rb``` in.
Then, create, in the same folder a file that we gonna to call, hum... Let say ```main.rb``` !<br />
Finally, open the file ```main.rb``` using your favorite text editor. We can finally start coding !<br />
<br />
First, we need to import Neogame, else we could'nt make our games with :<br />

```ruby
require_relative 'neogame_x_x'
```
<br />
And include it like this :<br />

```ruby
include Neogame
```
<br />
After doing that, we gonna, to like in Gosu, create our game window class, which extend from Neogame::Window :<br />

```ruby
class Game < Neogame::Window

  def initialize
    super Settings.new(640, 480, false, "Hello World!")
  end

  def update

  end

  def draw

  end

end
```
<br />
So what do we done exactly ? First we extended from the Neogame::Window class, which contain everything the window needs for your games. After that, in the contrsuctor "initialize", we passed to the super class the "Settings" of the windows (width, height, fullscreen, caption). And finally the update function is intended to use for make the game logic and the draw function is for drawing everything on the screen.<br />
<br />
And finally use that line to run the game :<br />

```ruby
Game.new.start
```

That's it ! You make your very first progam with Neogame, now let's go to the next : Drawing sprites !