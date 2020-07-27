If instead of using the hume command line tool you would rather integrate it in a Python (v3+ only) application, this is how you do it:
  
    from hume import Hume
    
    msg = {
        'level': 'warning',
        'msg': 'Hello World',
        'extra': {'Custom_variable': 'Some Custom Value'},
        'tags': ['test','example', 'extra'],
        'task': 'EXAMPLE',}
    
    Hume(msg).send()

And that's it.


