```html
`<!DOCTYPE html>``
``<``html ``lang``="``ru``">``
``<``head``>``
``<``meta ``charset``="``utf-8``">``
``<``meta ``name``="``viewport``"`` ``content``="``width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover``">``
``<``title``>``Юля ♥``</``title``>``
``<``script ``src``="``https://telegram.org/js/telegram-web-app.js``"></``script``>``
``<``style``>``
  ``*`` ``{`` ``box-sizing``:`` border-box``;`` ``-webkit-tap-highlight-color``:`` transparent``;`` ``}``
  ``html``,`` body`` ``{`` ``height``:`` ``100``%``;`` ``margin``:`` ``0``;`` ``overflow``:`` hidden``;`` ``}``
  ``body`` ``{``
    ``background``:`` radial-gradient``(``circle at ``50``% ``42``%``,`` #4a0a1e ``0``%``,`` #240614 ``45``%``,`` #0d0207 ``100``%``);``
    ``font-family``:`` -apple-system``,`` BlinkMacSystemFont``,`` ``"Segoe UI"``,`` Roboto``,`` sans-serif``;``
  ``}``
  ``canvas`` ``{`` ``position``:`` fixed``;`` ``inset``:`` ``0``;`` ``width``:`` ``100``%``;`` ``height``:`` ``100``%``;`` ``display``:`` block``;`` ``touch-action``:`` manipulation``;`` ``}``
  ``.hint`` ``{``
    ``position``:`` fixed``;`` ``left``:`` ``0``;`` ``right``:`` ``0``;``
    ``bottom``:`` calc``(``20``px ``+`` env``(``safe-area-inset-bottom``));``
    ``text-align``:`` center``;`` ``font-size``:`` ``12``px``;`` ``letter-spacing``:`` ``.12``em``;``
    ``color``:`` rgba``(``255``,`` ``190``,`` ``215``,`` ``.5``);``
    ``pointer-events``:`` none``;`` ``user-select``:`` none``;``
  ``}``
``</``style``>``
``</``head``>``
``<``body``>``
``<``canvas ``id``="``c``"></``canvas``>``
``<``div ``class``="``hint``">``нажми на сердце``</``div``>``
``<``script``>``
``(``function`` ``()`` ``{``
  ``const`` tg ``=`` window``.``Telegram ``&&`` window``.``Telegram``.``WebApp``;``
  ``if`` ``(``tg``)`` ``{``
    tg``.``ready``();``
    tg``.``expand``();``
    ``if`` ``(``tg``.``setHeaderColor``)`` tg``.``setHeaderColor``(``'#1a0409'``);``
    ``if`` ``(``tg``.``setBackgroundColor``)`` tg``.``setBackgroundColor``(``'#0d0207'``);``
  ``}``

  ``const`` canvas ``=`` document``.``getElementById``(``'c'``);``
  ``const`` ctx ``=`` canvas``.``getContext``(``'2d'``);``

  ``const`` ``WORD`` ``=`` ``'Юля'``;``
  ``const`` ``FONT`` ``=`` ``'-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif'``;``

  ``let`` ``W`` ``=`` ``0``,`` ``H`` ``=`` ``0``,`` ``DPR`` ``=`` ``1``;``
  ``let`` ``R`` ``=`` ``100``,`` cx ``=`` ``0``,`` cy ``=`` ``0``,`` fontSize ``=`` ``13``;``
  ``let`` letters ``=`` ``[],`` dust ``=`` ``[];``
  ``let`` beat ``=`` ``0``;``
  ``let`` prevTime ``=`` ``0``;``
  ``let`` firstBuild ``=`` ``true``;``

  ``// сердце задаётся неявно: (x² + y² − 1)³ − x²·y³ < 0``
  ``function`` heart``(``x``,`` y``)`` ``{``
    ``const`` a ``=`` x ``*`` x ``+`` y ``*`` y ``-`` ``1``;``
    ``return`` a ``*`` a ``*`` a ``-`` x ``*`` x ``*`` y ``*`` y ``*`` y``;``
  ``}``

  ``function`` layout``()`` ``{``
    ``DPR`` ``=`` ``Math``.``min``(``window``.``devicePixelRatio ``||`` ``1``,`` ``3``);``
    ``W`` ``=`` window``.``innerWidth``;``
    ``H`` ``=`` window``.``innerHeight``;``
    canvas``.``width ``=`` ``Math``.``round``(``W`` ``*`` ``DPR``);``
    canvas``.``height ``=`` ``Math``.``round``(``H`` ``*`` ``DPR``);``
    ctx``.``setTransform``(``DPR``,`` ``0``,`` ``0``,`` ``DPR``,`` ``0``,`` ``0``);``

    ``R`` ``=`` ``Math``.``min``(``W`` ``*`` ``0.38``,`` ``H`` ``*`` ``0.30``);``
    cx ``=`` ``W`` ``/`` ``2``;``
    cy ``=`` ``H`` ``/`` ``2`` ``+`` ``R`` ``*`` ``0.115``;``      ``// визуальный центр сердца``
    fontSize ``=`` ``Math``.``max``(``10``,`` ``R`` ``*`` ``0.095``);``

    buildLetters``(``firstBuild``);``
    buildDust``();``
    firstBuild ``=`` ``false``;``
  ``}``

  ``function`` buildLetters``(``animate``)`` ``{``
    letters ``=`` ``[];``
    ``const`` t0 ``=`` performance``.``now``()`` ``/`` ``1000``;``
    ``const`` stepX ``=`` fontSize ``*`` ``2.05``;``
    ``const`` stepY ``=`` fontSize ``*`` ``1.55``;``
    ``const`` box ``=`` ``R`` ``*`` ``1.35``;``

    ``let`` row ``=`` ``0``;``
    ``for`` ``(``let`` py ``=`` cy ``-`` box``;`` py ``<=`` cy ``+`` box``;`` py ``+=`` stepY``,`` row``++``)`` ``{``
      ``const`` shift ``=`` ``(``row ``%`` ``2``)`` ``?`` stepX ``*`` ``0.5`` ``:`` ``0``;``
      ``for`` ``(``let`` px ``=`` cx ``-`` box ``+`` shift``;`` px ``<=`` cx ``+`` box``;`` px ``+=`` stepX``)`` ``{``
        ``const`` nx ``=`` ``(``px ``-`` cx``)`` ``/`` ``R``;``
        ``const`` ny ``=`` ``(``cy ``-`` py``)`` ``/`` ``R``;``
        ``if`` ``(``heart``(``nx``,`` ny``)`` ``>`` ``-``0.05``)`` ``continue``;``   ``// вне сердца или у самой кромки``

        ``const`` ang ``=`` ``Math``.``random``()`` ``*`` ``Math``.``PI`` ``*`` ``2``;``
        ``const`` dist ``=`` ``R`` ``*`` ``(``1.3`` ``+`` ``Math``.``random``()`` ``*`` ``1.4``);``
        ``const`` size ``=`` fontSize ``*`` ``(``0.9`` ``+`` ``Math``.``random``()`` ``*`` ``0.2``);``

        letters``.``push``({``
          ``x``:`` cx ``+`` ``Math``.``cos``(``ang``)`` ``*`` dist``,``
          ``y``:`` cy ``+`` ``Math``.``sin``(``ang``)`` ``*`` dist ``*`` ``0.8``,``
          ``tx``:`` px``,`` ``ty``:`` py``,``
          ``ny``:`` ny``,``
          ``phase``:`` ``Math``.``random``()`` ``*`` ``Math``.``PI`` ``*`` ``2``,``
          ``hue``:`` ``328`` ``+`` ``Math``.``random``()`` ``*`` ``24``,``
          ``font``:`` size``.``toFixed``(``1``)`` ``+`` ``'px '`` ``+`` ``FONT``,``
          ``delay``:`` animate ``?`` ``Math``.``random``()`` ``*`` ``0.6`` ``:`` ``0``,``
          ``t0``:`` animate ``?`` t0 ``:`` t0 ``-`` ``100``
        ``});``
      ``}``
    ``}``
  ``}``

  ``function`` buildDust``()`` ``{``
    dust ``=`` ``[];``
    ``for`` ``(``let`` i ``=`` ``0``;`` i ``<`` ``48``;`` i``++``)`` ``{``
      dust``.``push``({``
        ``x``:`` ``Math``.``random``()`` ``*`` ``W``,``
        ``y``:`` ``Math``.``random``()`` ``*`` ``H``,``
        ``r``:`` ``0.6`` ``+`` ``Math``.``random``()`` ``*`` ``1.7``,``
        ``vy``:`` ``-``(``5`` ``+`` ``Math``.``random``()`` ``*`` ``14``),``
        ``vx``:`` ``(``Math``.``random``()`` ``-`` ``0.5``)`` ``*`` ``7``,``
        ``a``:`` ``0.06`` ``+`` ``Math``.``random``()`` ``*`` ``0.22``,``
        ``phase``:`` ``Math``.``random``()`` ``*`` ``Math``.``PI`` ``*`` ``2``,``
        ``hue``:`` ``330`` ``+`` ``Math``.``random``()`` ``*`` ``22``
      ``});``
    ``}``
  ``}``

  ``function`` draw``(``now``)`` ``{``
    ``const`` dt ``=`` ``Math``.``max``(``0``,`` ``Math``.``min``(``now ``-`` prevTime``,`` ``0.05``));``
    prevTime ``=`` now``;``

    beat ``*=`` ``Math``.``exp``(``-``dt ``*`` ``3.5``);``
    ``const`` scale ``=`` ``1`` ``+`` ``0.035`` ``*`` ``Math``.``sin``(``now ``*`` ``2.1``)`` ``+`` beat``;``

    ``// мягкое свечение за сердцем``
    ``const`` glow ``=`` ctx``.``createRadialGradient``(``cx``,`` cy``,`` ``0``,`` cx``,`` cy``,`` ``R`` ``*`` ``2.2``);``
    glow``.``addColorStop``(``0``,`` ``'rgba(255, 45, 110, 0.26)'``);``
    glow``.``addColorStop``(``0.45``,`` ``'rgba(255, 30, 90, 0.10)'``);``
    glow``.``addColorStop``(``1``,`` ``'rgba(255, 30, 90, 0)'``);``
    ctx``.``fillStyle ``=`` glow``;``
    ctx``.``fillRect``(``0``,`` ``0``,`` ``W``,`` ``H``);``

    ``// летящие пылинки``
    ``for`` ``(``let`` i ``=`` ``0``;`` i ``<`` dust``.``length``;`` i``++``)`` ``{``
      ``const`` d ``=`` dust``[``i``];``
      d``.``x ``+=`` d``.``vx ``*`` dt``;``
      d``.``y ``+=`` d``.``vy ``*`` dt``;``
      ``if`` ``(``d``.``y ``<`` ``-``10``)`` ``{`` d``.``y ``=`` ``H`` ``+`` ``10``;`` d``.``x ``=`` ``Math``.``random``()`` ``*`` ``W``;`` ``}``
      ``if`` ``(``d``.``x ``<`` ``-``10``)`` d``.``x ``=`` ``W`` ``+`` ``10``;``
      ``if`` ``(``d``.``x ``>`` ``W`` ``+`` ``10``)`` d``.``x ``=`` ``-``10``;``
      ``const`` flick ``=`` ``0.6`` ``+`` ``0.4`` ``*`` ``Math``.``sin``(``now ``*`` ``2`` ``+`` d``.``phase``);``
      ctx``.``globalAlpha ``=`` d``.``a ``*`` flick``;``
      ctx``.``fillStyle ``=`` ``'hsl('`` ``+`` d``.``hue ``+`` ``', 100%, 75%)'``;``
      ctx``.``beginPath``();``
      ctx``.``arc``(``d``.``x``,`` d``.``y``,`` d``.``r``,`` ``0``,`` ``Math``.``PI`` ``*`` ``2``);``
      ctx``.``fill``();``
    ``}``
    ctx``.``globalAlpha ``=`` ``1``;``

    ``// само сердце из слов``
    ctx``.``save``();``
    ctx``.``translate``(``cx``,`` cy``);``
    ctx``.``scale``(``scale``,`` scale``);``
    ctx``.``translate``(``-``cx``,`` ``-``cy``);``
    ctx``.``textAlign ``=`` ``'center'``;``
    ctx``.``textBaseline ``=`` ``'middle'``;``

    ``for`` ``(``let`` i ``=`` ``0``;`` i ``<`` letters``.``length``;`` i``++``)`` ``{``
      ``const`` l ``=`` letters``[``i``];``
      ``const`` p ``=`` ``(``now ``-`` l``.``t0 ``-`` l``.``delay``)`` ``/`` ``0.9``;``
      ``if`` ``(``p ``<=`` ``0``)`` ``continue``;``
      ``const`` e ``=`` p ``>=`` ``1`` ``?`` ``1`` ``:`` ``1`` ``-`` ``Math``.``pow``(``1`` ``-`` p``,`` ``3``);``
      ``const`` wob ``=`` ``Math``.``sin``(``now ``*`` ``1.5`` ``+`` l``.``phase``)`` ``*`` ``R`` ``*`` ``0.012``;``
      ``const`` px ``=`` l``.``x ``+`` ``(``l``.``tx ``-`` l``.``x``)`` ``*`` e ``+`` wob``;``
      ``const`` py ``=`` l``.``y ``+`` ``(``l``.``ty ``-`` l``.``y``)`` ``*`` e``;``

      ctx``.``globalAlpha ``=`` ``Math``.``min``(``1``,`` p ``*`` ``1.8``);``
      ctx``.``font ``=`` l``.``font``;``
      ``const`` light ``=`` ``56`` ``+`` ``14`` ``*`` ``(``l``.``ny ``+`` ``1``)`` ``/`` ``2`` ``+`` ``5`` ``*`` ``Math``.``sin``(``now ``*`` ``3`` ``+`` l``.``phase``);``
      ctx``.``fillStyle ``=`` ``'hsl('`` ``+`` l``.``hue``.``toFixed``(``0``)`` ``+`` ``', 96%, '`` ``+`` light``.``toFixed``(``0``)`` ``+`` ``'%)'``;``
      ctx``.``fillText``(``WORD``,`` px``,`` py``);``
    ``}``

    ctx``.``restore``();``
    ctx``.``globalAlpha ``=`` ``1``;``
  ``}``

  ``function`` loop``(``ts``)`` ``{``
    draw``(``ts ``/`` ``1000``);``
    requestAnimationFrame``(``loop``);``
  ``}``

  ``function`` tap``()`` ``{``
    beat ``=`` ``Math``.``min``(``0.2``,`` beat ``+`` ``0.16``);``
    ``if`` ``(``tg ``&&`` tg``.``HapticFeedback``)`` tg``.``HapticFeedback``.``impactOccurred``(``'medium'``);``
  ``}``

  canvas``.``addEventListener``(``'pointerdown'``,`` tap``);``

  ``let`` resizeTimer ``=`` ``null``;``
  window``.``addEventListener``(``'resize'``,`` ``function`` ``()`` ``{``
    clearTimeout``(``resizeTimer``);``
    resizeTimer ``=`` setTimeout``(``layout``,`` ``160``);``
  ``});``

  layout``();``
  requestAnimationFrame``(``loop``);``
``})();``
``</``script``>``
``</``body``>``
``</``html``>`
```