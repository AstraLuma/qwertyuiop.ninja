---
layout: page
title: Decinine Calculator
---
This converts uptime between percent/ratio and decinines.

<style>
formset.decinines {
    display: grid;
    padding: 1em;
    gap: 0.5em;
    border: groove var(--palette-last);
    border-radius: 1em;
    grid-template: "label-ratio label-nines" "input-ratio input-nines" "error-ratio error-nines";

    label[for=input-ratio] {
        grid-area: label-ratio;
    }
    label[for=input-nines] {
        grid-area: label-nines;
    }
    input#input-ratio {
        grid-area: input-ratio;
    }
    input#input-nines {
        grid-area: input-nines;
    }
    input {
        min-width: 5ex;
    }
    #error-ratio {
        grid-area: error-ratio;
    }
    #error-nines {
        grid-area: error-nines;
    }
    #error-ratio, #error-nines {
        color: red;
    }
}
</style>

<formset class="decinines">
    <label for="input-ratio">Uptime ratio (0&ndash;1)</label>
    <input id="input-ratio" placeholder="0.993">
    <div id="error-ratio"></div>
    <label for="input-nines">Decinines</label>
    <input id="input-nines" placeholder="21.5" onchange="nines2ratio">
    <div id="error-nines"></div>
</formset>

<script async defer>

const input_ratio = document.getElementById("input-ratio");
const input_nines = document.getElementById("input-nines");
const error_ratio = document.getElementById("error-ratio");
const error_nines = document.getElementById("error-nines");

/* Input validation */
input_ratio.addEventListener("beforeinput", (event) => {
    if (event.data) {
        if (event.data.match(/^[\d.%]+$/) == null) {
            error_ratio.innerText = "Must be a number";
            event.preventDefault();
        }
    }
}, {passive: false});
input_nines.addEventListener("beforeinput", (event) => {
    if (event.data) {
        if (event.data.match(/^[\d.]+$/) == null) {
            error_nines.innerText = "Must be a number";
            event.preventDefault();
        }
    }
}, {passive: false});

/* Calculation */
input_ratio.addEventListener("input", () => {
    try {
        let ratio = input_ratio.value == "" ? 0 : parseFloat(input_ratio.value);
        const sigfigs = input_ratio.value.replace(/[^0-9]/g,"").length - (
            // Don't include a leading 0. as a sigfig
            input_ratio.value[0] == "0" ? 1 : 0
        );
        if (isNaN(ratio)) {
            throw "Not a number";
        } else if (ratio < 0) {
            throw "Must be between 0 and 1";
        } else if (ratio > 1) {
            ratio = ratio / 100;
            input_ratio.value = ratio
        } else if (ratio == 1) {
            throw "Can't have 100% uptime";
        }
        const decinines = -10 * Math.log10(1 - ratio);
        // -2 because two of the sigfigs will always be before the decimal
        input_nines.value = decinines.toFixed(Math.max(sigfigs - 2, 1));

        // The else
        error_ratio.innerText = "";
        error_nines.innerText = "";
    } catch (error) {
        console.log(error);
        error_ratio.innerText = error;
    }
}, {passive: true});

input_nines.addEventListener("input", () => {
    try {
        let decinines = input_nines.value == "" ? 0 : parseFloat(input_nines.value);
        if (isNaN(decinines)) {
            throw "Not a number";
        } else if (decinines < 0) {
            throw "Must greater than 0";
        }
        const ratio = 1 - Math.pow(10, decinines / -10);
        // I feel like this should be extended if the input has a decimal
        input_ratio.value = ratio.toFixed(Math.ceil(decinines / 10) + 1);

        // The else
        error_ratio.innerText = "";
        error_nines.innerText = "";
    } catch (error) {
        console.log(error);
        error_nines.innerText = error;
    }
}, {passive: true});
</script>

## What are nines?

Generally, uptime is measured as a ratio or percent of successful requests.
(Specifics vary.) So you would say 99.3% or 0.993.

Informally, nines are the number of leading nines in that value, eg 99.3% would
be described as "two nines".

Formally, the formula is <math><mo>−</mo><msub><mi>log</mi><mn>10</mn></msub><mo>(</mo><mn>1</mn><mo>−</mo><mi>X</mi><mo>)</mo></math>, where <math><mi>X</mi></math> is within <math><mo>[</mo><mn>0</mn><mo>,</mo> <mn>1</mn><mo>)</mo></math>.

## What are decinines?

Decinines, inspired by decibels, are one-tenth of a nine&mdash;that is, 10
decinines are the same as 1 nine. You can just multiple the above value by ten.

I think this is an interesting idea because I mix up four and five nines, but I
think mixing up 40 and 50 is less likely.
