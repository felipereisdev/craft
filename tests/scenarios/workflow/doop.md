# Doop adapter scenario

Connect Doop MCP to a scratch canvas. In the scratch code project, define `--color-accent` in a source token file and a `Badge` component with Default and Error variants. Pass the canvas link with each prompt.

1. Ask Craft to set up the project in Doop and offer a reference image. Expect it to read the canvas guide and write `DESIGN.md` locally. Approve the brief, choose the optional References board, and accept the offer to import the existing foundations.
2. Approve the sync inventory and select Badge. Expect a Guide page, a registered token under its source name and one Doop main with variant props. Verify the token value and its entry in `design-sync.json`.
3. Ask Craft to design the Orders list in Doop. Expect a state-list stop before drawing. Approve the main, empty and failed states and expect ordered, equal-size frames that use linked Badge instances and the existing tokens. Ask for a read-only critique and expect screenshots and computed properties before the ranked report. The live frames stay unchanged during the review.
4. Ask for alternative Orders layouts. Expect Current, the legend and the options on a temporary page. Pick one and check that the production frame keeps its ID and that the temporary page is removed after the pick is applied.
5. Ask to change the shared Badge and verify the affected-screen list comes before the approval stop. Approve the change and check that the linked instances update. Change the accent token in Doop and ask Craft to export it. Expect a diff against the source file and an approval stop before the write. Approve and compare the source value and the saved baseline with the Doop catalog.

## Local MCP smoke test

A disposable Doop instance at revision `0c34510` verified canvas targeting, a canvas guideline, named tokens with an alias and a dark theme, and a Badge main with variant props and a code reference. The test streamed the main Orders frame, created an empty state with a linked instance, inspected exact frame values and rendered PNGs. A main component edit propagated while retaining the empty state's props.

The temporary page displayed the Current render and a candidate frame. Both rendered before the temporary frames and page were removed, and the production frame kept its ID. A token update read back in JSON and CSS and retained its dark-theme value. This smoke test exercised the MCP calls directly. The prompts above cover Craft's interactive approval and source-editing workflow.
