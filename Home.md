Welcome to the nodejs-dynamic-handlebars-example wiki!

This example node.js project used to look at the applicability of dynamic handlebars in nodejs+express.

How do we start to implement?

1) We have to create view folder to load main handlebars and partials folder to load partial handlebars.
* - View folder

  - PartialView folder

2) Have to create main handlebar page in View folder

3) Have to create partial handlebars page in Partial view folder

4) Route.js have to call the main handlebar page and should pass partial view using that.

Ex: 
` 
router.get('/app/:pagename', function(req, res){

    var pagename = req.params.pagename;

    res.render('main-master.handlebars',{

        mainPartial: function() {

             return pagename;

        } 

    });      
  
  });

`