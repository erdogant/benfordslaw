Let's check the the number of votes on different digits and determine whether it significantly deviates from benfords distribution.
Benford's Law has known distributions for the the first three digits. For other digits there is no distribution explicitly defined in classical Benford's Law.
However, we can assume a uniform distribution which is being done for every digit above 3 and for the last digits.


First digit test
####################################

In the following example we load the 2016 elections data of the USA for various candidates.
We will check whether the votes are fraudulent based on benfords distribution.

.. code:: python

	from benfordslaw import benfordslaw

	# Initialize
	bl = benfordslaw(pos=1, alpha=0.05)

	# Load elections example
	df = bl.import_example(data='elections_usa')

	# Extract election information.
	X = df['votes'].loc[df['candidate']=='Donald Trump'].values

	# Print
	print(X)
	# array([ 5387, 23618,  1710, ...,    16,    21,     0], dtype=int64)

	# Make fit
	results = bl.fit(X)

	# Plot
	bl.plot(title='Donald Trump')


.. |fig1| image:: ../figs/fig1.png

.. table:: 1st digit.
   :align: center

   +----------+
   | |fig1|   |
   +----------+



Second digit test
####################################

Let's check the the votes on the second digit and determine whether it significantly deviates from benfords distribution.

.. code:: python

	from benfordslaw import benfordslaw

	# Initialize
	bl = benfordslaw(pos=2)

	# Load elections example
	df = bl.import_example(data='elections_usa')

	# Extract election information.
	X = df['votes'].loc[df['candidate']=='Donald Trump'].values

	# Make fit
	results = bl.fit(X)

	# Plot
	bl.plot(title='Results of Donald Trump based on digit=2', barcolor=[0.5, 0.5, 0.5], fontsize=12, barwidth=0.4)


.. |fig2| image:: ../figs/fig2nd_digit_votes.png

.. table:: 2nd digit.
   :align: center

   +----------+
   | |fig2|   |
   +----------+



Third digit test
####################################

Let's check the the votes on the second digit and determine whether it significantly deviates from benfords distribution.

.. code:: python

	from benfordslaw import benfordslaw

	# Initialize
	bl = benfordslaw(pos=3)

	# Load elections example
	df = bl.import_example(data='elections_usa')

	# Extract election information.
	X = df['votes'].loc[df['candidate']=='Donald Trump'].values

	# Make fit
	results = bl.fit(X)

	# Plot
	bl.plot(title='Results of Donald Trump based on digit=3', barcolor=[0.5, 0.5, 0.5], fontsize=12, barwidth=0.4)


.. |fig6| image:: ../figs/fig6.png

.. table:: 3th digit.
   :align: center

   +----------+
   | |fig6|   |
   +----------+



All other digits [4-9] and last digits
#######################################

Benford's Law has known distributions for the the first three digits. All digits that come after (like pos=4), the distribution is not explicitly defined in classical Benford's Law. The significance of Benford's Law in data declines as you move to higher digit positions, since the influence of digit distributions decreases and approaches uniformity.
However, we can assume a uniform distribution which is being done for every digit above 3.


.. code:: python

	from benfordslaw import benfordslaw

	# Initialize
	bl = benfordslaw(pos=4)

	# Load elections example
	df = bl.import_example(data='elections_usa')

	# Extract election information.
	X = df['votes'].loc[df['candidate']=='Donald Trump'].values

	# Make fit
	results = bl.fit(X)

	# Plot
	bl.plot(title='Results of Donald Trump based on digit=4', barcolor=[0.5, 0.5, 0.5], fontsize=12, barwidth=0.4)


.. |fig5| image:: ../figs/fig5.png

.. table:: Fourth digit.
   :align: center

   +----------+
   | |fig5|   |
   +----------+




Last digit test
####################################

Let's check the the votes on the **last digit** and determine whether it significantly deviates from benfords distribution.
Benford's Law has known distributions for the the first three digits. For other digits there is no distribution explicitly defined in classical Benford's Law. However, we can assume a uniform distribution which is being done for every last digits.

.. code:: python

	from benfordslaw import benfordslaw

	# Initialize
	bl = benfordslaw(pos=-1)

	# Load elections example
	df = bl.import_example(data='elections_usa')

	# Extract election information.
	X = df['votes'].loc[df['candidate']=='Donald Trump'].values

	# Make fit
	results = bl.fit(X)

	# Plot
	bl.plot(title='Results of Donald Trump based on digit=-1', barcolor=[0.5, 0.5, 0.5], fontsize=12, barwidth=0.4)


.. |fig3| image:: ../figs/fig_last_digit_votes.png

.. table:: Last digit.
   :align: center

   +----------+
   | |fig3|   |
   +----------+


Second last digit test
####################################

Let's check the the votes on the **second last digit** and determine whether it significantly deviates from benfords distribution. Benford's Law has known distributions for the the first three digits. For other digits there is no distribution explicitly defined in classical Benford's Law. However, we can assume a uniform distribution which is being done for every last digits.

.. code:: python

	from benfordslaw import benfordslaw

	# Initialize
	bl = benfordslaw(pos=-2)

	# Load elections example
	df = bl.import_example(data='elections_usa')

	# Extract election information.
	X = df['votes'].loc[df['candidate']=='Donald Trump'].values

	# Make fit
	results = bl.fit(X)

	# Plot
	bl.plot(title='Results of Donald Trump based on digit=-2', barcolor=[0.5, 0.5, 0.5], fontsize=12, barwidth=0.4)


.. |fig4| image:: ../figs/fig_2nd_last_digit_votes.png

.. table:: Second last digit.
   :align: center

   +----------+
   | |fig4|   |
   +----------+



Pitfall: splitting data at a size cut-off
##########################################

Benford's law describes numbers that spread smoothly over several orders of magnitude. If you cut such a set at a value that is not a power of ten, both parts fail the test, even when nothing is wrong with the data. This matters in practice, because filtering by size ("only accounts above 50,000", "only small transactions") is a common first step before running the test.

In the example below the full set conforms. The same numbers, split at 50,000, fail in both parts: below the cut, values from 10,000 to 49,999 can only start with 1 to 4, so digits 5 to 9 are short; above the cut, values from 50,000 to 99,999 start with 5 to 9, so those digits are over-represented.

.. code:: python

	import numpy as np
	from benfordslaw import benfordslaw

	# Simulate 3,000 "county populations": log-normal, spread over ~4 orders of magnitude
	rng = np.random.default_rng(42)
	X = np.round(10 ** rng.normal(loc=4.45, scale=0.66, size=3000)).astype(int)

	bl = benfordslaw(pos=1, method='chi2')

	# The whole set conforms
	results = bl.fit(X)
	# P=0.379, MAD=0.0049

	# Split the very same numbers at 50,000
	small, large = X[X < 50000], X[X >= 50000]

	results = bl.fit(small)
	# N=1971, P=7.84e-27, MAD=0.0252
	bl.plot(title='Log-normal sample, values < 50,000')

	results = bl.fit(large)
	# N=1029, P=7.04e-51, MAD=0.0435
	bl.plot(title='Log-normal sample, values >= 50,000')


.. |fig5split| image:: ../figs/fig_split_small.png

.. table:: First digit of the part below the cut-off.
   :align: center

   +---------------+
   | |fig5split|   |
   +---------------+


.. |fig6split| image:: ../figs/fig_split_large.png

.. table:: First digit of the part above the cut-off.
   :align: center

   +---------------+
   | |fig6split|   |
   +---------------+


The same happens with real data. The 2020 US Census populations of all 3,143 counties conform (first digit P=0.845, MAD=0.0036). Split at 50,000, the 2,152 smaller counties give P=3.8e-22 and the 991 larger ones P=1.3e-42. A random split into groups of the same sizes conforms in both parts (P=0.78 and P=0.73), so the failure comes from the cut, not from making the groups smaller.

Cutting at a power of ten does not fix this either. Inside a narrow range the leading digits follow the local shape of the distribution, not Benford's law (for the counties: below 10,000, P=5.9e-80). The test should be run on the whole, unfiltered set. If you must compare subgroups, split them by something other than the size of the values themselves (for example region or year), and check that each subgroup still spans several orders of magnitude.



.. include:: add_bottom.add
