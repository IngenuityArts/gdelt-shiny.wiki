gdelt-shiny wiki

# Entry1: 
This looks like a really useful Shiny App. The challenge is with the **extendShinyjs** feature. You can see below that I've tried various things to sort it out but haven't figured it out. What should come after extendShinyjs(text = urlCode, functions = ????),

Here is the section of code that needs tuning:

`Custom tooltips for widgets
  shinyjs::useShinyjs(),
  shinyBS:::shinyBSDep,
  
  #push arguments to URL - is this right? I added: functions = c("pageCol")
  #Maybe this has clues?:   urlCode <- "shinyjs.pageURL = function(params){
  extendShinyjs(text = urlCode, functions = urlCode),

UI - layout --------------------------------------------------------------------------------
`

 
  
