Welcome to diplotocus' documentation!
======================================

.. raw:: html

   <center>
   <video width="100%" autoplay muted playsinline>
       <source src="_static/logo.mp4" type="video/mp4">
   </video>
   </center>

**Diplotocus** is a python package designed to render animations of `matplotlib <https://matplotlib.org/>`_ objects, in a *timeline* style.

Here's a quick example of the syntax of diplotocus compared to matplotlib:

.. raw:: html

     <style>
      pre { line-height: 125%; }
      td.linenos .normal { color: inherit; background-color: transparent; padding-left: 5px; padding-right: 5px; }
      span.linenos { color: inherit; background-color: transparent; padding-left: 5px; padding-right: 5px; }
      td.linenos .special { color: #000000; background-color: #ffffc0; padding-left: 5px; padding-right: 5px; }
      span.linenos.special { color: #000000; background-color: #ffffc0; padding-left: 5px; padding-right: 5px; }
      #cmpd3406c7e .hll { background-color: #ffffcc }
      #cmpd3406c7e .c { color: #0099FF; font-style: italic } /* Comment */
      #cmpd3406c7e .err { color: #AA0000; background-color: #FFAAAA } /* Error */
      #cmpd3406c7e .k { color: #006699; font-weight: bold } /* Keyword */
      #cmpd3406c7e .o { color: #555555 } /* Operator */
      #cmpd3406c7e .ch { color: #0099FF; font-style: italic } /* Comment.Hashbang */
      #cmpd3406c7e .cm { color: #0099FF; font-style: italic } /* Comment.Multiline */
      #cmpd3406c7e .cp { color: #009999 } /* Comment.Preproc */
      #cmpd3406c7e .cpf { color: #0099FF; font-style: italic } /* Comment.PreprocFile */
      #cmpd3406c7e .c1 { color: #0099FF; font-style: italic } /* Comment.Single */
      #cmpd3406c7e .cs { color: #0099FF; font-weight: bold; font-style: italic } /* Comment.Special */
      #cmpd3406c7e .gd { background-color: #FFCCCC; border: 1px solid #CC0000 } /* Generic.Deleted */
      #cmpd3406c7e .ge { font-style: italic } /* Generic.Emph */
      #cmpd3406c7e .ges { font-weight: bold; font-style: italic } /* Generic.EmphStrong */
      #cmpd3406c7e .gr { color: #FF0000 } /* Generic.Error */
      #cmpd3406c7e .gh { color: #003300; font-weight: bold } /* Generic.Heading */
      #cmpd3406c7e .gi { background-color: #CCFFCC; border: 1px solid #00CC00 } /* Generic.Inserted */
      #cmpd3406c7e .go { color: #AAAAAA } /* Generic.Output */
      #cmpd3406c7e .gp { color: #000099; font-weight: bold } /* Generic.Prompt */
      #cmpd3406c7e .gs { font-weight: bold } /* Generic.Strong */
      #cmpd3406c7e .gu { color: #003300; font-weight: bold } /* Generic.Subheading */
      #cmpd3406c7e .gt { color: #99CC66 } /* Generic.Traceback */
      #cmpd3406c7e .kc { color: #006699; font-weight: bold } /* Keyword.Constant */
      #cmpd3406c7e .kd { color: #006699; font-weight: bold } /* Keyword.Declaration */
      #cmpd3406c7e .kn { color: #006699; font-weight: bold } /* Keyword.Namespace */
      #cmpd3406c7e .kp { color: #006699 } /* Keyword.Pseudo */
      #cmpd3406c7e .kr { color: #006699; font-weight: bold } /* Keyword.Reserved */
      #cmpd3406c7e .kt { color: #007788; font-weight: bold } /* Keyword.Type */
      #cmpd3406c7e .m { color: #FF6600 } /* Literal.Number */
      #cmpd3406c7e .s { color: #CC3300 } /* Literal.String */
      #cmpd3406c7e .na { color: #330099 } /* Name.Attribute */
      #cmpd3406c7e .nb { color: #336666 } /* Name.Builtin */
      #cmpd3406c7e .nc { color: #00AA88; font-weight: bold } /* Name.Class */
      #cmpd3406c7e .no { color: #336600 } /* Name.Constant */
      #cmpd3406c7e .nd { color: #9999FF } /* Name.Decorator */
      #cmpd3406c7e .ni { color: #999999; font-weight: bold } /* Name.Entity */
      #cmpd3406c7e .ne { color: #CC0000; font-weight: bold } /* Name.Exception */
      #cmpd3406c7e .nf { color: #CC00FF } /* Name.Function */
      #cmpd3406c7e .nl { color: #9999FF } /* Name.Label */
      #cmpd3406c7e .nn { color: #00CCFF; font-weight: bold } /* Name.Namespace */
      #cmpd3406c7e .nt { color: #330099; font-weight: bold } /* Name.Tag */
      #cmpd3406c7e .nv { color: #003333 } /* Name.Variable */
      #cmpd3406c7e .ow { color: #000000; font-weight: bold } /* Operator.Word */
      #cmpd3406c7e .w { color: #bbbbbb } /* Text.Whitespace */
      #cmpd3406c7e .mb { color: #FF6600 } /* Literal.Number.Bin */
      #cmpd3406c7e .mf { color: #FF6600 } /* Literal.Number.Float */
      #cmpd3406c7e .mh { color: #FF6600 } /* Literal.Number.Hex */
      #cmpd3406c7e .mi { color: #FF6600 } /* Literal.Number.Integer */
      #cmpd3406c7e .mo { color: #FF6600 } /* Literal.Number.Oct */
      #cmpd3406c7e .sa { color: #CC3300 } /* Literal.String.Affix */
      #cmpd3406c7e .sb { color: #CC3300 } /* Literal.String.Backtick */
      #cmpd3406c7e .sc { color: #CC3300 } /* Literal.String.Char */
      #cmpd3406c7e .dl { color: #CC3300 } /* Literal.String.Delimiter */
      #cmpd3406c7e .sd { color: #CC3300; font-style: italic } /* Literal.String.Doc */
      #cmpd3406c7e .s2 { color: #CC3300 } /* Literal.String.Double */
      #cmpd3406c7e .se { color: #CC3300; font-weight: bold } /* Literal.String.Escape */
      #cmpd3406c7e .sh { color: #CC3300 } /* Literal.String.Heredoc */
      #cmpd3406c7e .si { color: #AA0000 } /* Literal.String.Interpol */
      #cmpd3406c7e .sx { color: #CC3300 } /* Literal.String.Other */
      #cmpd3406c7e .sr { color: #33AAAA } /* Literal.String.Regex */
      #cmpd3406c7e .s1 { color: #CC3300 } /* Literal.String.Single */
      #cmpd3406c7e .ss { color: #FFCC33 } /* Literal.String.Symbol */
      #cmpd3406c7e .bp { color: #336666 } /* Name.Builtin.Pseudo */
      #cmpd3406c7e .fm { color: #CC00FF } /* Name.Function.Magic */
      #cmpd3406c7e .vc { color: #003333 } /* Name.Variable.Class */
      #cmpd3406c7e .vg { color: #003333 } /* Name.Variable.Global */
      #cmpd3406c7e .vi { color: #003333 } /* Name.Variable.Instance */
      #cmpd3406c7e .vm { color: #003333 } /* Name.Variable.Magic */
      #cmpd3406c7e .il { color: #FF6600 } /* Literal.Number.Integer.Long */
      #cmpd3406c7e { position: relative; display: grid; overflow: hidden; --pos: 85%;
          font-size: 14px;}
      #cmpd3406c7e .pane .highlight {}
      #cmpd3406c7e .pane { grid-area: 1 / 1; position: relative;background:white;
                color: #24292f; padding: 2em 1em 0.6em; }
      #cmpd3406c7e .pane .highlight, #cmpd3406c7e .pane pre {
      border: 1px solid #c8c8c8; border-radius: 6px;
      background: #f1f3f3; margin: 0; padding: 0; line-height: 1.4; }
      #cmpd3406c7e .pane.right { clip-path: inset(0 0 0 var(--pos)); }
      #cmpd3406c7e .label { position: absolute; top: .5em; font: 600 12px sans-serif; opacity: .6; }
      #cmpd3406c7e .pane.left .label { left: 1em; }
      #cmpd3406c7e .pane.right .label { right: 1em; }
      #cmpd3406c7e .handle { position: absolute; top: 0; bottom: 0; left: var(--pos);
      width: 20px; margin-left: -10px; cursor: ew-resize; touch-action: none;
      background: linear-gradient(#2b7de9, #2b7de9) center / 3px 100% no-repeat; }
      #cmpd3406c7e .handle::after { content: "↔"; position: absolute; top: 50%; left: 50%;
      transform: translate(-50%, -50%); width: 28px; height: 28px; border-radius: 50%;
      background: #2b7de9; color: #fff; display: flex; align-items: center;
      justify-content: center; font-size: 18px; }
      #cmpd3406c7e .pane .copybtn {display: none !important}
  </style>

  <div id="cmpd3406c7e">
    <div class="pane left"><span class="label">Diplotocus</span><div class="highlight"><pre><span></span>  <span class="kn">import</span> <span class="nn">diplotocus</span> <span class="k">as</span> <span class="nn">dpl</span>
    <span class="kn">import</span> <span class="nn">numpy</span> <span class="k">as</span> <span class="nn">np</span>

    <span class="c1">#We define our Timeline, the object that handles all animations on our figure</span>
    <span class="n">tl</span> <span class="o">=</span> <span class="n">dpl</span><span class="o">.</span><span class="n">Timeline</span><span class="p">(</span><span class="n">xlim</span><span class="o">=</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span><span class="mi">6</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">pi</span><span class="p">),</span><span class="n">ylim</span><span class="o">=</span><span class="p">(</span><span class="o">-</span><span class="mi">1</span><span class="p">,</span><span class="mi">1</span><span class="p">))</span>


    <span class="c1">#We generate data points</span>
    <span class="n">x</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">linspace</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span><span class="mi">6</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">pi</span><span class="p">,</span><span class="mi">200</span><span class="p">)</span>
    <span class="n">y</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">cos</span><span class="p">(</span><span class="n">x</span><span class="p">)</span>

    <span class="c1">#We create a plot() object</span>
    <span class="n">p</span> <span class="o">=</span> <span class="n">dpl</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="n">x</span><span class="p">,</span><span class="n">y</span><span class="p">)</span>

    <span class="c1">#We draw its data points sequentially</span>
    <span class="n">p</span><span class="o">.</span><span class="n">draw</span><span class="p">(</span><span class="n">duration</span><span class="o">=</span><span class="mi">100</span><span class="p">)</span>
    <span class="n">tl</span><span class="o">.</span><span class="n">animate</span><span class="p">(</span><span class="n">p</span><span class="p">)</span>

    <span class="c1">#We render our video</span>
    <span class="n">tl</span><span class="o">.</span><span class="n">save_video</span><span class="p">(</span><span class="n">path</span><span class="o">=</span><span class="s1">&#39;demo.mp4&#39;</span><span class="p">)</span>
   </pre></div>
   <center>
   <video width="640" height="460" autoplay loop muted playsinline>
   <source src="_static/demo_simple.mp4" type="video/mp4">
   </video>
   </center>
   </div>
   <div class="pane right"><span class="label">Matplotlib</span><div class="highlight"><pre><span></span>  <span class="kn">import</span> <span class="nn">matplotlib.pyplot</span> <span class="k">as</span> <span class="nn">plt</span>
   <span class="kn"> import</span> <span class="nn">numpy</span> <span class="k">as</span> <span class="nn">np</span>

    <span class="c1">#We set the xlim and ylim</span>
    <span class="n">plt</span><span class="o">.</span><span class="n">xlim</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span><span class="mi">6</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">pi</span><span class="p">)</span>
    <span class="n">plt</span><span class="o">.</span><span class="n">ylim</span><span class="p">(</span><span class="o">-</span><span class="mi">1</span><span class="p">,</span><span class="mi">1</span><span class="p">)</span>

    <span class="c1">#We generate data points</span>
    <span class="n">x</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">linspace</span><span class="p">(</span><span class="mi">0</span><span class="p">,</span><span class="mi">6</span><span class="o">*</span><span class="n">np</span><span class="o">.</span><span class="n">pi</span><span class="p">,</span><span class="mi">200</span><span class="p">)</span>
    <span class="n">y</span> <span class="o">=</span> <span class="n">np</span><span class="o">.</span><span class="n">cos</span><span class="p">(</span><span class="n">x</span><span class="p">)</span>

    <span class="c1">#We create a plot() object</span>
    <span class="n">p</span> <span class="o">=</span> <span class="n">plt</span><span class="o">.</span><span class="n">plot</span><span class="p">(</span><span class="n">x</span><span class="p">,</span><span class="n">y</span><span class="p">)</span>





    <span class="c1">#We render our plot</span>
    <span class="n">plt</span><span class="o">.</span><span class="n">show</span><span class="p">()</span>
   </pre></div>
   <center>
   <img width="640" height="460" style="width:610px;height:460px" src="_static/demo_simple.png"/>
   </center>
   </div>
    <div class="handle"></div>
    <script>
    function clearSelection()
   {
   if (window.getSelection) {window.getSelection().removeAllRanges();}
   else if (document.selection) {document.selection.empty();}
   }
    (() => {
      const el = document.getElementById("cmpd3406c7e");
      const handle = el.querySelector(".handle");
      const move = e => {
        const r = el.getBoundingClientRect();
        const pct = Math.min(100, Math.max(0, (e.clientX - r.left) / r.width * 100));
        el.style.setProperty("--pos", pct + "%");
        clearSelection();
      };
      handle.addEventListener("pointerdown", e => {
        handle.setPointerCapture(e.pointerId);
        handle.addEventListener("pointermove", move);
      });
      handle.addEventListener("lostpointercapture", () =>
        handle.removeEventListener("pointermove", move));
    })();
    </script>
    </div>

**Diplotocus** also features a Web GUI that lets you put your animations together visually, in a timeline-like manner:

.. image:: _static/Web_GUI.png
   :width: 700
   :target: notebooks/GUI.html

Get started by :doc:`Installing Diplotocus <notebooks/installation>`, and follow the :doc:`Quick-Start guide <notebooks/quick-start>`.
For examples, see the :doc:`Examples <notebooks/examples>` page.

.. toctree::
   :maxdepth: 2
   :caption: Getting Started

   notebooks/installation
   notebooks/quick-start

.. toctree::
   :maxdepth: 2
   :caption: Library reference
   
   notebooks/timeline
   notebooks/plot_objects
   notebooks/animations
   notebooks/easings
   notebooks/projects
   notebooks/GUI
   notebooks/examples

.. toctree::
   :maxdepth: 2
   :caption: API Reference

   api/index
