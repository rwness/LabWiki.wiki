---
title: "TheNessLab : Running Jupyter Notebooks on the server"
---

<div id="page">

<div id="main" class="aui-page-panel">

<div id="main-header">

<div id="breadcrumb-section">

1.  [TheNessLab](index.html)
2.  [The Ness Lab Wiki](The-Ness-Lab-Wiki_11436042.html)
3.  [HPCnode 1 Documentation](HPCnode-1-Documentation_11436057.html)

</div>

# <span id="title-text"> TheNessLab : Running Jupyter Notebooks on the server </span>

</div>

<div id="content" class="view">

<div class="page-metadata">

Created by <span class="author"> Robert Ness</span>, last modified by
<span class="editor"> Yetasha Harry-Paul</span> on Dec 01, 2020

</div>

<div id="main-content" class="wiki-content group">

If you want to use Jupyter Notebooks to develop R or Python code or in
exploring your data it is best to create and run the notebooks on
`HPCNODE1` and tap into that notebook from your local computer. To tap
into notebooks running on HPCNODE1 is a little convoluted, but basically
follows these steps

1.  Connect to HPCNODE1 and start a jupyter notebook session
2.  On your local computer tap into the notebook session running on
    HPCNODE1
3.  Open a browser window on your computer to use jupyter notebook

## 1. Connect to HPCNODE1 and start a jupyter notebook session

------------------------------------------------------------------------

You connect to the server as usual using ssh Once connected you can
start a jupyter session by adding a couple of extra options

    jupyter-notebook --no-browser --notebook-dir="/"

The first option `--no-browser` tells jupyter not to send the output to
the browser on HPCNODE1 - which makes sense, because HPCNODE1 doesn't
have a monitor or keyboard, let alone a browser! The second option
`--notebook-dir="/"` tells jupyter to have your jupyter dashboard open
in the root of the computer. It allows you to move around the entire
file structure of HPCNODE1 and to create notebooks in your projects or
your home folders.

When you run this command jupyter will start a server and spew a lot of
stuff onto the screen. There is one important piece of information you
need to record. In the below picture I have circled the **port** that
jupyter is sending all its information to. Normally that information
just goes straight to the browser, but in this case we told it not to
send its information to the browser, so its got to go somewhere!

<span
class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="attachments/11436072/11436070.png"
class="confluence-embedded-image" draggable="false"
data-image-src="attachments/11436072/11436070.png"
data-unresolved-comment-count="0" data-linked-resource-id="11436070"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="finding your port.png"
data-base-url="https://wiki.utm.utoronto.ca"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="11436072"
data-linked-resource-container-version="8" height="400" /></span>

  

In this example the port is 8818. You will need that for the next
step...

**TIP** if you run your jupyter server in your tmux session then it
won't be turned off every time you disconnect from the server. I highly
recommend you make a new pane in your tmux session and start a jupyter
server and just tap into that same server every time you want to work on
a notebook on HPCNODE1

## 2. On your local computer tap into the notebook session running on HPCNODE1

------------------------------------------------------------------------

The next step is to attach your computer to the HPCNODE1 and tap into
that port (e.g. 8818) where all the information from jupyter is being
sent.

To do this open a new terminal on your computer and type the following
command:

    ssh -N -f -L localhost:8818:localhost:8818 utorid@hpcnode1.utm.utoronto.ca

In this case you would replace 8818 with whatever port number you
recorded above. You would also obviously replace your utorid. If
sucessful this command will prompt you for your password and that's it.
You should leave that terminal window open to keep the connection of
your computer to HPCNODE 1 active.

## 3. Open a browser window on your computer to use jupyter notebook

------------------------------------------------------------------------

Now you simply open a browser (chrome, safari, etc) and type in the
following URL:

<span class="nolink">`http://localhost:8818`</span>

It should open the Jupyter dashboard at the root of HPCNODE1's file
structure:

<span
class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="attachments/11436072/11436071.png"
class="confluence-embedded-image" draggable="false"
data-image-src="attachments/11436072/11436071.png"
data-unresolved-comment-count="0" data-linked-resource-id="11436071"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="jupyterdashboard.png"
data-base-url="https://wiki.utm.utoronto.ca"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="11436072"
data-linked-resource-container-version="8" height="400" /></span>

  

## Common errors

------------------------------------------------------------------------

- If your connection to HPCNODE1 is broken you will lose the connection
  to jupyter. If you were smart enough to run jupyter in a tmux session
  you can simply redo step's 2 and 3 and carry on working. If you didn't
  use tmux you have to do all the steps over again.

- In step 2 your are connecting to HPCNODE1 from your computer. You
  don't first ssh into HPCNODE1 and then connect to HPCNODE1 from within
  itself

<span style="letter-spacing: 0.0px;">Note: if after a long time out you
are asked for your jupyter token again, ssh as usual and type:</span>

    jupyter notebook list

This will provide you with a list of currently running servers and their
tokens:

<span
class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><img src="attachments/11436072/50758501.png"
class="confluence-embedded-image" draggable="false"
data-image-src="attachments/11436072/50758501.png"
data-unresolved-comment-count="0" data-linked-resource-id="50758501"
data-linked-resource-version="1" data-linked-resource-type="attachment"
data-linked-resource-default-alias="Screen Shot 2020-12-01 at 9.28.08 PM.png"
data-base-url="https://wiki.utm.utoronto.ca"
data-linked-resource-content-type="image/png"
data-linked-resource-container-id="11436072"
data-linked-resource-container-version="8" height="71" /></span>

  

## Alternate

If you want to run jupyter LAB you can use this command as an
alternative

    jupyter-lab --no-browser --notebook-dir="/"

##  Port Selection

If you want to use a specific port you can add --port as an option:

    jupyter-lab --no-browser --notebook-dir="/" --port 8890

  

  

</div>

<div class="pageSection group">

<div class="pageSectionHeader">

## Attachments:

</div>

<div class="greybox" align="left">

<img src="images/icons/bullet_blue.gif" width="8" height="8" /> [finding
your port.png](attachments/11436072/11436070.png) (image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" />
[jupyterdashboard.png](attachments/11436072/11436071.png) (image/png)  
<img src="images/icons/bullet_blue.gif" width="8" height="8" /> [Screen
Shot 2020-12-01 at 9.28.08 PM.png](attachments/11436072/50758501.png)
(image/png)  

</div>

</div>

</div>

</div>

<div id="footer" role="contentinfo">

<div class="section footer-body">

Document generated by Confluence on May 22, 2024 11:44

<div id="footer-logo">

[Atlassian](https://www.atlassian.com/)

</div>

</div>

</div>

</div>
