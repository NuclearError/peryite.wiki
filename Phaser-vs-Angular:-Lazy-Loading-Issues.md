## Loading non-Angular JS scripts inside an Angular partial

In order to get scripts inside partials to load correctly, I'm using this [ngLoadScript](https://gist.github.com/endorama/7369006).

## Initial problem with Phaser

When attempting to integrate a Phaser project into an AngularJS partial, I found that Phaser's boot/preload process was running ahead of the JS scripts loading in the partial. The game eventually loads if you keep hitting refresh, which shows that it is ultimately functional, but there is some kind of conflict between the Angular lazy load process and Phaser's own innate perception of when files are loaded.

### The standard way to implement Phaser scripts

NB. the type attribute and other peripheral information has been removed for brevity

    <div id='phaser-container'></div>
    <script src="projects/phaser/js/phaser.js"></script>
    <script src="projects/phaser/js/states/Boot.js"></script> 
    <script src="projects/phaser/js/states/Preload.js"></script>
    <script src="projects/phaser/js/states/Home.js"></script>
    <script src="projects/phaser/js/states/Game.js"></script
    <script src="projects/phaser/js/prefabs/etc"></script>
    <script src="projects/phaser/js/main.js"></script>

Phaser needs to run through Boot, Preload, Home and Game in order and doesn't like the order of files being changed. The file that ultimately starts the whole process (in my case) is 'main.js' which already appears last in the list, where you'd expect it to be.

What seems to be happening is that AngularJS is lazy-loading up to the Boot state, which is then running, which requires the other files. The Home state is able to load successfully (sometimes) but because the Game state is much larger this is frequently where the process halts. The Phaser states seem to have no way of noticing that the scripts are not fully loaded, possibly because Phaser expects the app to be standalone rather than occurring within an Angular partial.

There's something about the lazy-loading process of Angular that isn't suited to the Phaser process, but I haven't found a better way of loading script tags in an Angular partial yet.

## Potential solution: untested idea so far

Ideally I'd want the scripts in the Angular partial to all be loaded completely before the Phaser Boot state begins doing its work. This seems a little silly since the Phaser Boot / Preload states are supposed to be able to give the user some visual feedback on how the files are getting on with loading, but if these states cannot see that the Angular scripts are not fully loaded, they cease to do their job properly.

This is the script from Phaser's main.js file:

    Azura.game = new Phaser.Game(640, 320, Phaser.AUTO, 'phaser-container'); 
    Azura.game.state.add('Boot', Azura.Boot);
    Azura.game.state.add('Preload', Azura.Preload);
    Azura.game.state.add('Home', Azura.Home); 
    Azura.game.state.add('Game', Azura.Game);
    Azura.game.state.start('Boot'); 

What I'd like to do is build some kind of event listener that fires when all script tags within the phaser.html Angular partial have finished loading. The event that fires could then trigger the `state.start('Boot')` method.

See [Creating a Directive that Adds Event Listeners](https://docs.angularjs.org/guide/directive)