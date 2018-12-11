Most DIALS programs work with data blocks, reflections tables or both, and take libtbx PHIL commands as input - while it would be possible to write the code for this each time you write a program, this would be inefficient so there is some "boiler plate" we have which makes this simpler:

```python
from __future__ import absolute_import, division

import iotbx.phil
from dials.util.options import OptionParser
from dials.util.options import flatten_reflections
from dials.util.options import flatten_datablocks
from dials.util.options import flatten_experiments

help_message = '''
A helpful message which explains how the program is run
'''

# Define the master PHIL scope for this program
phil_scope = iotbx.phil.parse('''
output {
  reflections = stronger.pickle
    .type = path
}
bool_parameter = False
  .type = bool
integer_parameter = 0
  .type = int
''')


def run(args=None, phil=phil_scope):
  """
  parse_args(args : [string] = sys.argv[1:],
             phil : [libtbx.phil.scope] = phil_scope)

  Run the script, parsing arguments found in 'args' (default: sys.argv[1:]) 
  and using the PHIL scope defined in 'phil' (default: phil_scope, 
  the master PHIL scope for this program).
  """
  import libtbx.load_env
  from libtbx.utils import Sorry
  usage = "%s [options] [datablock.json] strong.pickle" % \
          libtbx.env.dispatcher_name

  parser = OptionParser(
      usage=usage,
      phil=phil,
      read_reflections=True,
      read_datablocks=True,
      check_format=False,
      epilog=help_message)

  params, options = parser.parse_args(args=args, show_diff_phil=True)

  datablocks = flatten_datablocks(params.input.datablock)
  reflections = flatten_reflections(params.input.reflections)

  if len(reflections) != 1:
    raise Sorry("Exactly one reflection file needed")
  if len(datablocks) != 1:
    raise Sorry("Exactly one 1 datablock required")
```

etc.

Finally,

```python
if __name__ == '__main__':
  run()
```

