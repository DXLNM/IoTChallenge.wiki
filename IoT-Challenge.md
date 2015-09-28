Welcome to the IoTChallenge wiki!

## List of Materials:

* 3 x Raspberry Pi model B (optional with case): http://www.amazon.com/gp/product/B00T87CSAG?psc=1&redirect=true&ref_=oh_aui_detailpage_o03_s00

* 3 x micro-Sd cards (16,32 or 64 gb): http://www.amazon.com/Samsung-Class-Adapter-MB-MP64DA-AM/dp/B00IVPU7AO/

* 3 x PIR Motion Sensor Detectors: http://www.amazon.com/gp/product/B00FDPO9B8?psc=1&redirect=true&ref_=oh_aui_detailpage_o00_s00

* 9 x Female - Female Jumper cables: http://www.amazon.com/40pcs-Female-2-54mm-Jumper-2x40pcs/dp/B00GSE2S98/ref=pd_sim_23_7?ie=UTF8&refRID=19F21NYS7Y9YFJP6JA57

* 3 x Power Supply 5v (could be your phone charger :) : http://www.amazon.com/Micro-Charger-Raspberry-Pi-Devices/dp/B00GU45MJ4

* 3 x USB Camera (We used Microsoft´s LifeCam HD Cameras): http://www.amazon.com/Microsoft-LifeCam-Cinema-720p-Webcam/dp/B009CPC6QA/ref=sr_1_3?s=pc&ie=UTF8&qid=1443410511&sr=1-3&keywords=microsoft+usb+hd+camera


## PIR Motion Sensor and Raspberry Pi 2 wiring diagram:

You'll need to wire the PIR Motion Sensor to the Raspberry Pi 2, use the following diagram:

![PIR Motion Sensor and Raspberry Pi 2 wiring](https://b4gvsq-bn1305.files.1drv.com/y3pOGdIcyawpsiIYIzPJPxRb0ybWaKG2CFzuD6umNw4Ka4VIRt7uf769qfSjVoNacRQdbTk97sCoK_KaoJL7vONzUzQU3FOiYU6LQ5_k4opGisA6SBov-vThuG1i7-p1wfNKKfWYL9soxIirF1UZDsngw/Diag%201.JPG?psid=1)

Follow this diagram for the PIR Motion Sensor:

![PIR Motion Sensor Diagram](https://qumcgq-bn1305.files.1drv.com/y3pxupoS7i3NMboHD7LX_L32Es_TSw6K9SrvFOxQpTftlZz6nHZ9l4hQ2xQuWMYgraWuz-SNCJsGZotBdf5OMvVAdU08uyT-IjavGfdiODift_dZSIUnWu3gbPMA4fS0QViLu6SRJq4Gn1FCEqtXGX0BGye8JFM9SeJCx1GlGy4138/Diag%202.JPG?psid=1)

**Note**: you can use the Sensitivity and Time Delay potentiometers to adjust PIR Motion Sensor.

The end result will look like this:

![PIR Motion Sensor and Raspberry Pi 2 wired](https://qumcgq-bn1305.files.1drv.com/y3p1FylnXqO0IG22pEG5nRjgTBJwl_oBNsxnMdNWJvu5gcMmM_8PNCdgyQtczBfc86byCRlp9Tickr97eHqHHkg7HtfcObVPys3xxnzvWTWo9uO1mPLGU2t9hbA7d6eZdVZWzG6WNJSJAqtuBRxEZRDrATHnIAhy2mHS6liAUdXTuM/Diag%204.jpg?psid=1)

![PIR Motion Sensor and Raspberry Pi 2 wired](https://qumcgq-bn1305.files.1drv.com/y3pYlyZTU0iqv5rD2DjE7dBApUWuf_cnYP-yjhuN7VroXotY0Oek5mdRsey0R6InVVs7rZigmJ2-GWkOkcD9AV-sAqHOQEt6q1BqT1Mm28l3qB4ifcz29N0KrUDYQLdHCRVrPcIaGH51tgkeupQnyctJFH7iVRhhjLvxm2ezZGkYcw/Diag%203.jpg?psid=1)


## Stalls Setup

You'll need to set-up 3 stalls (could be 3 bowls in a table also):

![Stalls Setup](https://qumcgq-bn1305.files.1drv.com/y3pSdqX_ly4O8iKAgzwa8cBvuBuafAiuiJIQYhNFKmL-sRbanuADvl-se4Qr4F2E5VzR-qsYporxUh3dLZ73xBMOOzO0pfrRtYkFxOcRXasklI8rKhJnjLMKUx3v0MwjeidEuOpK5brm8smEOMdDhVi5t4ooIW0kNlVwEDMhuFOq2M/Diag%205.jpg?psid=1)

**Notes:**

* Cameras need to be adjusted to capture people's faces
* You'll need to have 3 lines
* You'll need to use a router to connect the Raspberry Pi's to the internet (or you could use the Oficial Raspberry Pi 2 wireless dongle).

This is how the project works:

![Project Flow Diagram](https://qumcgq-bn1305.files.1drv.com/y3pl8bAEjpqrN9gkz9yMU9vnWRfGK8KuhQkgJQtU_ZiEzkZu1cc0ewM09I12tu6J_vyDCcjh5BzsugfRP23d9hxpXLTIo4VOGpNUTPiDp3ioMubHqVMuD3BDgvUO-_JyuYhtGWmulvugB_jXgTxnLga2Mj9iHAgWoM5ROh-YeCgaac/Diag%206.jpg?psid=1)

## Technologies

The following diagram describes the Technologies being used in the project:

![IoT Solution and Technologies](https://qumcgq-bn1305.files.1drv.com/y3pXopqFHXZ1mKZ8o8W8SxuHMUsa3-JpElNnLDgO2lpRnlNyLRaQ2Cj1LhQgcc49sYy5wPWCofvi_d6kVJWVjEO8c3iPvSRhnkatys1Mc0L7hi7ikpu31mHHRTKo_1y7ru0Iy_3LTAk_WOSdK1kOzn99POwFiQfLcjfxKtpLtQos0A/Diag%207.jpg?psid=1)

**Note:** We're leveraging on Project Oxford to guess peoples age and sex (https://www.projectoxford.ai/face)

##Appendix

* Raspberry Pi 2 Supported Micro SD Cards: http://www.raspberry-pi.co.uk/2012/06/07/compatible-sd-cards/

