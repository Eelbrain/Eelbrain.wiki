The `kit2fiff` conversion utility is part of MNE-Python. It can be started from a bash terminal (Linux) with:

```
$ mne kit2fiff
```

Or from a Python session (Windows and Linux):

```
>>> import mne
>>> mne.gui.kit2fiff()
```

The GUI should look something like the following:

![GUI Overview](https://dl.boxcloud.com/api/2.0/internal_files/361135261827/versions/381721822227/representations/png_paged_2048x2048/content/1.png?access_token=1!LIKLm5hhxdu9X7X3TRFurz9UX0IsMbaxj6O6kNTeoYLq64pXXimOpbsJ3xiSqu1a-RYFmp_RJkzrOto6BE7EZ9b8OGi6NtXqqkOAxZEKjH7Nrs3cFBDYL99F3WxBjm1Cj8NjLcnngsZjuUUq0nsF5-Muq882b4HR__Y-mFbj_3rieT5G08kdmIgpkEqT22IGODVgkAsGAOGU6coRsFOpfGGI2bMxfZS40nt6fDkDsbN15T_gl11XMWhme6BQ493bwPD1OuYzcasNkkK_JVpmtZpRS5pBewBmHV98A8a6ENrxx9CfhdXMCJPJo_zdEi9GAGrjtcFMhmgxU5g8cZkasZ04Tjt6LLNokKhP-ym-wVdjH5hO0BNxhKuCkeArvQ4zvhXJhK5cJfKgBb87V6AY3l38B1HERcKlLpFMFVqFbA2gcdvb7yCEafbsbQbtflRzN6Goxi3ZdUAY3YIZE7RjRJ_S3Pv3uO_JdXyoHa3fOz_vR_2cNnFHb8Xx_gK65GnTb5ZcAfRmPPUjGsw4dwxCkF-HtwFgzax3sSgZS1TzTOZwHh6wzpGJdcNLwvaSZpUz5A..&box_client_name=box-content-preview&box_client_version=1.58.3)

Sections:

## 1. Pre-marker

Select the file containing the pre-marker. Once selected, the markers should appear in the middle view (you might have to click-drag the mouse on the view). At first, only the blue (final) markers are visible because only one set is selected.

## 2. Post-marker

Select the second set of markers. Now, the pre (red), post(green) and combined (blue) markers should be visible.

## 3. Combine

Change the way the markers are combined. The default (`Transform`) is to use the pre-markers and move them half-way to the post-marker position. Alternatively, they can be averaged.

## 4. Other files

- `Data`: The MEG data
- `Digitizer Head Shape`: *.hsp file from the head shape digitizer
- `Digitizer Fiducials`: *.elp file from the head shape digitizer

## 7. Exclude markers

If a marker is bad even after combining pre- and post-markers, it can be turned off here.

## 6. Events

Select the appropriate settings for extracting events from the data file.

- `Value Coding`: How to convert `*.sqd` channel indexes to `*.fif` event values. The first two options treat successive channels as bits of a binary number. The last option uses the channel index as event value. 
- `Channels`: specify the channels that contain events
- `Threshold`: Threshold for detecting events in the analog trigger channel 

Use the `Find Events` button to test the settings.

## 7. Save

Once all settings are correct, use the `Save FIFF...` button to save. Once saving is in progress, you can use the `Clear All` button and move on to the next participant.


# Defective Markers

Sometimes individual markers are defective, as in the example below:

![Files added](https://dl.boxcloud.com/api/2.0/internal_files/361145221040/versions/381731438240/representations/png_paged_2048x2048/content/1.png?access_token=1!RWRwd9w7L5Xn0ms2Yif-zjgVX5erfPHEznnsN2gH7lpT-QmXTECA_rvQscucRqSdUnXR5hHUXCuMrQ-9Rs0FyfMH4pkWldA2Rlvv6wzTCm_ycwHioP3HKmOs8Tx6ZqJju9ZscEXMeHCWwERHp1VDcMSWfiesb8qh10sCCHo8yK-Vn9sIxnys7aD7OoRhDp5RD0Gbr9YiYMbaWXrTK6nNf6osc7ND5gRJb6x2j5a9-y6IIfD9qBMdP4UaP5qyJye0q9OVqEnWA_R3Ww0jKJt01XMxaSaHR7bJEzRgnWJl0oLlrZ4uINNW8SJUqAIZE6UgXAd_pcju44veXW19ey06B2MH_wuX2yh4mqv90WvEmsxTmpAx-VdWPDlpdvJpPEG2GnAFP1AsAp9KEuWtG0HwMxlowkm4hQGcKvwx0bcZY4b_u5BrqdUYeR1I1ivgvCeuK-Q2sOFx_XuuHJRlClQzLhjdc0Zagcovup4IBABb016PURN_SCM5fZ_LRfwlvJTmTHi0vdEhyjo2zLTV8Cp-eXte-2QM2sr2XO3-UB6xGOqCSdCFMe8EQf3CpQJa_EcIcw..&box_client_name=box-content-preview&box_client_version=1.58.3)

It looks like the red central forehead marker is off. To find out what its index is, check the `Label` checkbox in section 1 (it is marker 2). Uncheck the `2` box in section 2 to not use the defective marker for fitting.

![Marker turned off](https://dl.boxcloud.com/api/2.0/internal_files/361138198950/versions/381725671350/representations/png_paged_2048x2048/content/1.png?access_token=1!koZPqQsnQbuTEZ4ugjTIM9usQxDfxiIQym97Yc1M27MAepC3xtbmpI3ZAvMltsOolp_mT1dlciB_YgRRrZ3jTG4E5XNxqhtkd_iraSDs0gPMhdBJobgSrjxNTJLPB085Uv9_t-J-zya3uNswlbfjVDIsJW89I45Or-UvzWGWuHdYBwsvcPINiw9zTB9WS3zWPu6pVbDOU4lcYCqR_PKlG9FiZTnDjdD0p9TU6kQd5YTWPpOoRO8Se3HbwFKcoOgY1GesTWwV0n4gHI-MNCt8m4_gMvNiIKdOJw0wjz51L_0OpbW6fOcNuDsmxt-xYeutoCUu89IF9eJdgLsJzlRfeGpCfJ4h9jFN5VT7t_UHnqmKJn_peLIUUVPLT1qDAC9-H3zGextMHT2KGHYPSgyPWUA1dGcpSEzGfuBesefkS0vuIXtzWyXtRLU2EPfcQqvpn6jI08wtXhYQ4cRMBAxpGMhChlvBBfEliSUdNN4GYCQ8ACrJdjT4FOb4oGRYYqRIwcjLhoKgL_iG69QTE_w-qZt5tzIHIkK5yOznirLkBzTyu5tv-y51Hbt2ous7B-eyfg..&box_client_name=box-content-preview&box_client_version=1.58.3)