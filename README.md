## Checkout software for shops that sell by weight

A cashier enters **750 g** while a scale is offline. The scale reconnects and sends **330 g**. Which quantity ends up on the bill?

If the scale overwrites the entry, the bill at ₹200 per kg drops from **₹150 to ₹66**. [Replay the simulated ₹84 undercharge](https://sohamproficient.github.io/tarebench/#cart) or [run the test against your own checkout](https://github.com/Sohamproficient/tarebench/blob/main/docs/checkout.md).

In a [simulated Posnic checkout](https://github.com/Posnic/POS/issues/367#issuecomment-8198886708), a pending scale request overwrote the cashier’s entry. The [regression test and proposed fix](https://github.com/Sohamproficient/POS/compare/ddf0d85adbd14c0ee00cdb3e6eee630266fd0261...a9a4722a8fc3a40fade5f521cccfacd45898c598) show how to preserve the edit until the cashier asks for another reading.

### Try the tools

- **[TareBench](https://github.com/Sohamproficient/tarebench)** replays 20 simulated scale scenarios. [Open the demo](https://sohamproficient.github.io/tarebench/) to try a duplicate reading and unplug the scale. No hardware needed.
- **[TareBench Fieldbook](https://github.com/Sohamproficient/tarebench-fieldbook)** helps compare a physical scale reading, the checkout quantity and the amount charged. Save the results as a Markdown report.

Open Source POS has merged my fixes for [item CSV imports](https://github.com/opensourcepos/opensourcepos/pull/4964), [missing stock records](https://github.com/opensourcepos/opensourcepos/pull/4965) and [missing data on the login and sales screens](https://github.com/opensourcepos/opensourcepos/pull/4966).

If you’ve seen a checkout use the wrong weight, [share the smallest example you can reproduce](https://github.com/Sohamproficient/tarebench/issues). Include the order of events and the expected quantity. Please use fictional data.
