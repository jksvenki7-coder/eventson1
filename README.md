# eventson1<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Event & Catering Packages</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      max-width: 700px;
      margin: 20px auto;
      padding: 20px;
      background: #f9f9f9;
      color: #333;
    }
    h1, h2 {
      text-align: center;
    }
    .packages {
      display: flex;
      justify-content: space-between;
      margin-bottom: 25px;
    }
    .package-btn {
      background: #eee;
      border: none;
      border-radius: 6px;
      padding: 15px 10px;
      flex: 1;
      margin: 0 5px;
      font-weight: bold;
      cursor: pointer;
      transition: background-color 0.3s ease;
    }
    .package-btn.selected {
      background-color: #007bff;
      color: white;
    }
    .price-range {
      font-size: 0.8em;
      margin-top: 5px;
      color: #555;
    }
    .service-list {
      margin-top: 20px;
    }
    .service-item {
      margin: 10px 0;
      display: flex;
      align-items: center;
      justify-content: space-between;
      background: white;
      padding: 10px 15px;
      border-radius: 5px;
      box-shadow: 0 2px 4px rgb(0 0 0 / 0.1);
    }
    .service-btn {
      border: none;
      border-radius: 5px;
      padding: 7px 14px;
      color: #fff;
      cursor: pointer;
      font-weight: bold;
      transition: background-color 0.3s ease;
    }
    .service-btn.add {
      background-color: #28a745;
    }
    .service-btn.remove {
      background-color: #dc3545;
    }
    .selected-services {
      margin-top: 30px;
      background: #fff;
      padding: 15px;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgb(0 0 0 / 0.12);
    }
    .selected-services ul {
      padding-left: 20px;
    }
    .selected-services li {
      margin-bottom: 8px;
    }
  </style>
</head>
<body>

  <h1>Event & Catering Packages</h1>

  <div class="packages" id="packages">
    <!-- Packages buttons go here -->
  </div>

  <div id="serviceSection" style="display:none;">
    <h2 id="selectedPackageName"></h2>
    <div class="service-list" id="servicesList">
      <!-- Services go here -->
    </div>

    <div class="selected-services" id="selectedServicesSection" style="display:none;">
      <h3>Selected Services:</h3>
      <ul id="selectedServicesList"></ul>
    </div>
  </div>

<script>
  const packages = [
    {id: 'silver', name: 'Silver', range: '50,000 - 100,000'},
    {id: 'gold', name: 'Gold', range: '100,000 - 300,000'},
    {id: 'diamond', name: 'Diamond', range: '300,000 - 500,000'},
    {id: 'platinum', name: 'Platinum', range: '500,000 - 800,000'},
  ];

  const services = [
    {id: 'decoration', name: 'Decoration'},
    {id: 'celebrity', name
