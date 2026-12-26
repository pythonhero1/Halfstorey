# Halfstorey

A concept website for a made-up architecture studio, by [Oderinde Stephen](https://oderindestephen.com). The page is a building and the menu is a lift: you start on the roof and ride down to the front door.

![The Halfstorey opening, with Look up standing behind orange walls](docs/roof.jpg)

Live site: [halfstorey.vercel.app](https://halfstorey.vercel.app/). [Read the case study](https://halfstorey.vercel.app/case-study/) or [watch the walkthrough](video/halfstorey-walkthrough.mp4).

## Floor by floor

- **Roof:** the headline stands behind the walls and sinks as you scroll.
- **4, Houses:** four homes hung at split levels.
- **3, Library:** steel lift doors slide open onto a timber library.
- **2, Stairs:** pick one of five stairs to see its steps drawn from their measurements.
- **1, Studio:** how a project runs, laid out as a staircase.
- **G, Front door:** a contact form.

| Stairs | Front door | Phone |
| --- | --- | --- |
| ![The stair picker](docs/stairs.jpg) | ![The front door](docs/door.jpg) | <img src="docs/phone.jpg" alt="The opening on a phone" width="200"> |

## How it works

- Plain HTML and CSS, with no build step. The lift, the doors and the stair picker use no JavaScript.
- Scroll effects use CSS scroll timelines. Browsers without them show the same page with the doors already open.
- The contact form is a demo and sends nothing.
- Checked from 320 to 1920 pixels wide, with no problems found by axe.
- Motion switches off for people who ask for less of it.

## Run it

Open `index.html` in a browser. To put it online, deploy the folder as it is, with no framework or build command.

## Credits

Photos from [Pexels](https://www.pexels.com). The buildings shown are other architects' work, used as stand-ins. Fonts: Big Shoulders Display and Instrument Sans, both under the SIL Open Font License. Halfstorey is not a real studio.
