# Congestion Forecasting Service

## General Information and Purpose

**Service Name/Title**: Congestion forecasting  
**Description and Purpose**: Short-term forecasts (day-ahead) of grid congestion.  
**Owner/Contact Information**: TAU  

---

## Functional Requirements

- The system should be able to use grid state forecast values as well as data concerning grid topology and characteristics.  
- Perform a comparison between grid state variables and grid constraints.  
- Provide grid’s congestion forecast for the day ahead with one-hour resolution.  
- The system should be able to publish the forecast results to the message broker.  
- The system should be able to receive necessary data from the message broker.  

---

## Non-Functional Requirements

- State forecast should be available and updated (every hour).  
- Data concerning grid topology and characteristics should be available.  
- 99.9% uptime for the service.  

---

## Service Interfaces

Grafana or similar graphical data visualization tool will be used to visualize any predictions or forecasts made by the system. Grafana has a premade HTTP API, so no additional interfaces need to be made for our implementation.  

---

## Data Model

- **Entities and relationships**  
- **Database schema**  

(*Details to be defined as implementation progresses*)  

---

## Integration and Dependencies

- **External dependencies**  
- **System dependencies**  
- **Third party integrations**  
- **HEDGE-IOT Edge Devices/interfaces and cloud services integration**  
- **Integration with the App Store**  
- **Integration with the data space**  

---

## Security and Privacy

- **Data Sensitivity**  
- **Access Control**  
- **Audit Logs**  

---

## Performance Considerations

- **Stress testing**  
- **Response times**  

---

## Deployment and Environment

- **Configuration**  
- **CI/CD**  
- **Monitoring and Logging**  

---

## Testing and Validation

- **Test cases**  
- **Automated testing tools**  
- **Acceptance tests**  
