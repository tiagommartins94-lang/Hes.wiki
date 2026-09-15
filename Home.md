Welcome to the Hes wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Step Progress Bar</title>

    <style>

        /* =========================================================
           RESET
        ========================================================= */

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            min-height: 100vh;

            display: flex;
            align-items: flex-start;
            justify-content: center;

            padding: 30px;

            background: #f5f7fb;

            font-family:
                -apple-system,
                BlinkMacSystemFont,
                "Segoe UI",
                Roboto,
                Arial,
                sans-serif;
        }


        /* =========================================================
           PROGRESS WRAPPER
        ========================================================= */

        .steps-progress {
            width: 100%;
            max-width: 750px;

            position: relative;

            display: flex;
            justify-content: space-between;
            align-items: flex-start;
        }


        /* =========================================================
           BACKGROUND CONNECTING LINE
        ========================================================= */

        .steps-progress::before {
            content: "";

            position: absolute;

            top: 20px;

            left: 12.5%;
            right: 12.5%;

            height: 3px;

            background: #dce3ed;

            border-radius: 10px;

            z-index: 0;
        }


        /* =========================================================
           INDIVIDUAL STEP
        ========================================================= */

        .step {
            flex: 1;

            position: relative;

            z-index: 2;

            display: flex;
            flex-direction: column;
            align-items: center;

            text-align: center;
        }


        /* =========================================================
           STEP CIRCLE
        ========================================================= */

        .step-circle {
            width: 40px;
            height: 40px;

            display: flex;
            align-items: center;
            justify-content: center;

            border-radius: 50%;

            background: white;

            border: 3px solid #dce3ed;

            color: #8491a6;

            font-size: 16px;
            font-weight: 700;

            transition:
                transform 0.25s ease,
                background-color 0.25s ease,
                border-color 0.25s ease,
                color 0.25s ease,
                box-shadow 0.25s ease;
        }


        /* =========================================================
           STEP LABEL
        ========================================================= */

        .step-label {
            margin-top: 10px;

            font-size: 12px;
            font-weight: 600;

            color: #7d899c;

            transition: color 0.25s ease;
        }


        /* =========================================================
           ACTIVE STEP
        ========================================================= */

        .step.active .step-circle {
            background: #5048e5;

            border-color: #5048e5;

            color: white;

            transform: scale(1.08);

            box-shadow:
                0 0 0 8px rgba(80, 72, 229, 0.12);
        }

        .step.active .step-label {
            color: #5048e5;

            font-weight: 700;
        }


        /* =========================================================
           COMPLETED STEP
        ========================================================= */

        .step.completed .step-circle {
            background: #5048e5;

            border-color: #5048e5;

            color: white;

            font-size: 0;
        }


        /* Replace number with checkmark */
        .step.completed .step-circle::before {
            content: "✓";

            font-size: 20px;
            font-weight: 700;

            color: white;
        }


        .step.completed .step-label {
            color: #5048e5;
        }


        /* =========================================================
           COMPLETED CONNECTOR
        ========================================================= */

        .step.completed::after {
            content: "";

            position: absolute;

            top: 19px;

            left: 50%;

            width: 100%;

            height: 3px;

            background: #5048e5;

            z-index: -1;
        }


        /* Don't draw a line after the last step */
        .step:last-child::after {
            display: none;
        }


        /* =========================================================
           RESPONSIVE
        ========================================================= */

        @media (max-width: 500px) {

            body {
                padding: 20px 8px;
            }

            .step-circle {
                width: 34px;
                height: 34px;

                font-size: 14px;
            }

            .steps-progress::before {
                top: 17px;
            }

            .step.completed::after {
                top: 16px;
            }

            .step-label {
                font-size: 10px;
            }

        }

    </style>

</head>

<body>

    <div class="steps-progress">


        <!-- STEP 1 -->
        <div class="step completed">

            <div class="step-circle">
                1
            </div>

            <div class="step-label">
                User Info
            </div>

        </div>


        <!-- STEP 2 -->
        <div class="step active">

            <div class="step-circle">
                2
            </div>

            <div class="step-label">
                Address
            </div>

        </div>


        <!-- STEP 3 -->
        <div class="step">

            <div class="step-circle">
                3
            </div>

            <div class="step-label">
                Order Info
            </div>

        </div>


        <!-- STEP 4 -->
        <div class="step">

            <div class="step-circle">
                4
            </div>

            <div class="step-label">
                Comments
            </div>

        </div>

    </div>

</body>
</html>