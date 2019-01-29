Most DIALS programs work with data blocks, reflections tables or both, and take libtbx PHIL commands as input - while it would be possible to write the code for this each time you write a program, this would be inefficient so there is some "boiler plate" we have which makes this simpler:

```python
"""
A docstring

This can double as a helpful message which explains how the program is run.
"""

from __future__ import absolute_import, division

import logging
import iotbx.phil


# Define a logger
logger = logging.getLogger('dials.logger_name')
debug, info, warn = logger.debug, logger.info, logger.warning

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


def do_stuff(datablocks, reflections, params):
  # Write the behaviour of the program as functions and classes outside run()
  info('Hello world!')


def run(args=None, phil=phil_scope):
  """
  run(args : [string] = sys.argv[1:],
      phil : libtbx.phil.scope = phil_scope)

  Run the script, parsing arguments found in 'args' (default: sys.argv[1:]) 
  and using the PHIL scope defined in 'phil' (default: phil_scope, 
  the master PHIL scope for this program).

  Try to keep this function minimal, defining only what is necessary to run
  the program from the command line.
  """
  import libtbx.load_env
  from dials.util import log
  from libtbx.utils import Sorry
  from dials.util.options import OptionParser
  from dials.util.options import flatten_reflections
  from dials.util.options import flatten_datablocks
  from dials.util.options import flatten_experiments

  usage = "%s [options] [datablock.json] strong.pickle" % \
          libtbx.env.dispatcher_name

  parser = OptionParser(
      usage=usage,
      phil=phil,
      read_reflections=True,
      read_datablocks=True,
      check_format=False,
      epilog=__doc__)

  params, options = parser.parse_args(args=args, show_diff_phil=False)

  # Configure the logging
  log.config(
    self.params.verbosity,
    info=self.params.output.log,
    debug=self.params.output.debug_log,
  )

  # Log the PHIL diff
  # Log the diff phil
  diff_phil = parser.diff_phil.as_str()
  if diff_phil:
    logger.info('The following parameters have been modified:\n%s',
                diff_phil)

  datablocks = flatten_datablocks(params.input.datablock)
  reflections = flatten_reflections(params.input.reflections)

  if len(reflections) != 1:
    raise Sorry("Exactly one reflection file needed")
  if len(datablocks) != 1:
    raise Sorry("Exactly one 1 datablock required")

  do_stuff(datablocks, reflections, params)


if __name__ == '__main__':
  run()
```

