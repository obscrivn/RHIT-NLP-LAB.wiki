Name: Jonathan Spychalski

Category: AI, NLP

Date: March 2022

Edit this file with a text editor (not Word!)

Objectives
What I hope to accomplish during this project:

list item 1
list item 2
list item 3
This is an link

list item
list item
list item
list item
list item
Image Chatbots

Write your code or tutorial
CSS

@media screen and (-webkit-min-device-pixel-ratio: 0) {
  body:first-of-type pre::after {
    content: 'highlight: ' attr(class);
  }
  body {
    background: linear-gradient(45deg, blue, red);
  }
}

@import url('print.css');
@page:right {
 margin: 1cm 2cm 1.3cm 4cm;
}

@font-face {
  font-family: Chunkfive; src: url('Chunkfive.otf');
}

div.text,
#content,
li[lang=ru] {
  font: Tahoma, Chunkfive, sans-serif;
  background: url('hatch.png') /* wtf? */;  color: #F0F0F0 !important;
  width: 100%;
}
HTML

    
         
             
         
    
This is an note

Javascript

(function(){
    var init, ed, qt, first_init, DOM, el, i, mce = 0;
};
Other

class ntp {
    case $operatingsystem {
        centos, sles, redhat: {
        $service_name = 'ntpd'
        $conf_template = 'ntp.conf.erb'
        $default_servers = [ "192.168.100.10","192.168.100.20", ]                                   }
                    }
    if $servers == undef {
        $servers_real = $default_servers
                }
        else {
            $servers_real = $servers
            }

    package { 'ntp':
            ensure => installed,
            }

    service { 'ntp':
            name => $service_name,
            ensure => running,
            enable => true,
            subscribe => File['ntp.conf'],
        }

    file { 'ntp.conf':
            path => '⁄etc⁄ntp.conf',
            ensure => file,
            require => Package['ntp'],
            content => template("ntp/${conf_template}"),
        }
}
Supported languages Here is a complete list of supported languages:

1c-zapros, 1c-kod, abap, as, ada, amigados, apache, applescript, arduino, asp, asm, autoit, bash, c, c#, c++, coffee, css, default, delphi, dws, diff, erlang, go, haskell, ini, ilogic, java, js, less, lisp, lua, matlab, reg, miva, monkey, batch, mysql, objc, plsql, perl, pgsql, php, ps, python, r, ruby, rust, sass, scala, scheme, sh, swift, tex, tsql, vim, vb, vbnet, xhtml, yaml, zsh

Note: marking lines as important You can mark some lines as important so they appear highlighted. You can specify single numbers, comma separted, a range, or a combination.

 ... 
Add some notes for the editor
Cupcake ipsum dolor sit amet. Danish muffin tart bear claw chupa chups I love. Gingerbread gummies chocolate bar I love halvah dessert.

Toffee sweet roll pastry jelly-o. Dragée danish fruitcake applicake icing wafer chocolate bar. Bear claw candy tootsie roll tart cheesecake cake marshmallow gingerbread. Liquorice jelly-o cheesecake cake wafer halvah.

I love cookie wafer gingerbread sweet roll tootsie roll jujubes lollipop. I love carrot cake dragée wafer cotton candy lemon drops cotton candy. Pudding chocolate bar candy chocolate tart soufflé cake I love. Sugar plum pastry tootsie roll bonbon.

Halvah cotton candy danish jelly-o sweet roll muffin carrot cake. Jelly gummies soufflé dragée chocolate bar tart sesame snaps. Bear claw icing topping ice cream bear claw I love. Cake pudding sweet roll sesame snaps chocolate cake croissant bonbon topping.

I love donut chupa chups. Marzipan cookie apple pie chocolate cookie. Muffin cookie halvah chocolate bar. Croissant toffee dragée unerdwear.com tiramisu dragée.