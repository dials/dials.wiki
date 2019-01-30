Most DIALS programs work with data blocks, reflections tables or both, and take libtbx PHIL commands as input - while it would be possible to write the code for this each time you write a program, this would be inefficient so there is some "boiler plate" we have which makes this simpler:

```python
"""
A docstring

This can double as a helpful message which explains how the program is run.
"""

from __future__ import absolute_import, division, print_function

import logging
import sys

import iotbx.phil


# Define a logger
log = logging.getLogger('dials.logger_name')

# Define the master PHIL scope for this program
phil_scope = libtbx.phil.parse('''
output {
  reflections = stronger.pickle
    .type = path
}
bool_parameter = False
  .type = bool
integer_parameter = 0
  .type = int
''')


def do_stuff(experiments, reflections, params):
  """Write the behaviour of the program as functions and classes outside run()"""
  log.info('Hello world!')
  # Return the output
  if params.output_experiments:
    return reflections, experiments
  else:
    return reflections, None


def write_out(reflections, experiments=None):
  """This needs more thought..."""
  pickle.dump(reflections)
  if experiments:
    # Pseudo-code
    experiments.to_file()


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
  import dials.util.log
  from dials.util.options import OptionParser
  from dials.util.options import flatten_reflections
  from dials.util.options import flatten_experiments

  usage = "dials.command_name [options] experiments.json strong.pickle"

  parser = OptionParser(
      usage=usage,
      phil=phil,
      read_reflections=True,
      read_experiments=True,
      check_format=False,
      epilog=__doc__)

  params, options = parser.parse_args(args=args, show_diff_phil=False)

  # Configure the logging
  dials.util.log.config(
    self.params.verbosity,
    info=self.params.output.log,
    debug=self.params.output.debug_log,
  )

  # Log the PHIL diff
  # Log the diff phil
  diff_phil = parser.diff_phil.as_str()
  if diff_phil:
    log.info('The following parameters have been modified:\n%s',
             diff_phil)

  expermients = flatten_experiments(params.input.experiments)
  reflections = flatten_reflections(params.input.reflections)

  if len(reflections) != 1:
    sys.exit("Exactly one reflection file needed")
  if len(experiments) != 1:
    sys.exit("Exactly one 1 experiment list required")

  reflections_out, experiments_out = do_stuff(experiments, reflections, params)

  write_out(reflections_out, experiments_out)


if __name__ == '__main__':
  try:
    run()
  except Exception as e:
    halraiser(e)
```

