# Week 2

## Job Stories

_Wanneer ... wil ik ... zodat ik ..._

1. **Wanneer** ik een match krijg **wil ik** deze een bericht sturen **zodat ik** kennis kan maken. 
2. **Wanneer** ik iemand zijn profiel zie, **wil ik** kunnen zien naar wat voor muziek diegene luistert **zodat ik** kan zien of we dezelfde smaak hebben. 
3. **Wanneer** een match na een kennismaking niet een match blijkt **wil ik** deze kunnen verwijderen, **zodat ik** alleen gekwalificeerde matches heb. 
4. **Wanneer** ik een match heb gemaakt **wil ik** daar een melding van krijgen **zodat ik** daarna met diegene kan chatten. 
5. **Wanneer** ik op zoek ben naar matches **wil ik** in een bepaalde stad kunnen zoeken **zodat ik** matches krijg in de stad waar ik woon. 

## HTML breakdown job story

Job Story:

_**Wanneer** ik iemand zijn profiel zie, **wil ik** kunnen zien of we naar dezelfde muziek luisteren **zodat ik** kan zien of we dezelfde smaak hebben._ 
```html
<body>

<header>
 <nav>
 </nav>
</header>

<main>
 <section class='grid'>

  <section id='profile-info>
   <h1></h1>
   <h2></h2>
  </section>

  <section id='bio'>
   <p></p>
  </section>

  <section id='spotify-playlist>
   <h3>Featured songs Spotify playlist<h3>
    <ul>
     <li>
      <img>
      <h4></h4>
      <p></p>
     </li>
     <li>
      <img>
      <h4></h4>
      <p></p>
     </li>
    </ul>
   </section>

   <section id='like-dislike-button>
   </section>

  </section>
 </main>
</body
```
**Uren verdeling HTML**

* HTML: 10 uur
* CSS: 10 uur
* Javascript: 20 uur
* Node.JS: 20 uur

# Week 2

Research Progressive Enchancement:

Progressive Enchancement is a methodoly that allows Web Developers to concentrate on building the best possible websites by starting with a rock-solid foundation and then adding enchancements to it. 

The first layer is HTML, the second layer is CSS and the third layer is Javascript.

Example

Source: https://www.smashingmagazine.com/2009/04/progressive-enhancement-what-it-is-and-how-to-use-it/

First layer HTML:

```html

<form action="save_order.php" method="post">
        <fieldset>
            <legend>Order of Navigation</legend>
            <ol>
                <li id="homepage-12">Homepage <label for="menu-id-12">Change the order for Homepage</label><input type="text" name="homepage-12" id="menu-id-12" value="1" /></li>
                <li id="contact-23">Contact Us <label for="menu-id-23">Change the order for Contact Us</label><input type="text" name="contact-23"  id="menu-id-23" value="2" /></li>
                <li id="about-16">About Us <label for="menu-id-16">Change the order for About Us</label><input type="text" name="about-16"  id="menu-id-16" value="3" /></li>
                <li id="latest-14">Latest News <label for="menu-id-14">Change the order for Latest News</label><input type="text" name="latest-14"  id="menu-id-14" value="4" /></li>
            </ol>
        </fieldset>
        <p><input type="submit" value="Save new order" /></p>
    </form>

```

Second layer CSS:

```css
name="code">
    <style type="text/css">
        form { width: 50%; margin: 0 auto;  }
        fieldset { background: #555555; padding: 1em; }
        legend { border: 1px #513939 solid; background: #FAFAFA;}
        label { position: absolute; margin-left: -999em; }
        ol { list-style: none; position: relative; }
        body { font: 100% serif; }
        ol li { border: 1px #FFF solid; background: #FAFAFA; padding: 0.7em; }
        ol li:hover { border: 1px #513939 solid; }
        input[type='text'] { width: 2em; text-align: center; position: absolute; left: 40%; }
    </style>
```

Third layer Javascript:

```Javascript
<script type=“text/javascript”>
        $(document).ready(function() {
            $(‘input’).hide();
            $(‘ol’).sortable({items: ‘li’,
                update: function(event, ui) {
                    var new_order = $(‘ol’).sortable(‘toArray’);
                    $.each(new_order, function(i, element) {
                        $(‘input[name=‘+element+’]‘).attr(‘value’, i+1);
                    });
                    $.post(“save_order.php”, {
                        ‘new_order’: $(‘form’).serialize()
                    })
                }
            });
        });
    </script>
```

# Week 3 

How I will use progressive enchancement:

I will personally use progressive enchancement by displaying a playlist and highlighting songs that match in green so users will know which songs match. 

CTA's on the web application will be distinguished by using buttons that catch the users eye and use a different color than the content around it. 

I tried to imitate the button that I made in my style guide: 

```css
.playlist-button {
    margin-left: auto;
    margin-right: auto;
    margin-top: 2rem;
    width: 20rem;
    height: 3rem;
    border-radius: 25px;
    background-color: #1DB954;
    box-shadow: 0 6px 6px 0 rgba(0, 0, 0, 0.2);
}
```

# Week 3

For the job story I would like to display both the users their playlists next to each other when a users compares the playlist and highlight in green which songs match. I got the feedback that maybe this would be to much content on a small screen for a user and that I had to find a more simple solution to let users compare their playlists. 

# Week 4 

# Week 5
