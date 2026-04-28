
# Getting Started with Verizon

## Introduction

The Verizon Edge Discovery Service API can direct your application clients to connect to the optimal service endpoints for your Multi-access Edge Computing (MEC) applications for every session. The Edge Discovery Service takes into account the current location of a device, its IP anchor location, current network traffic and other factors to determine which 5G Edge platform a device should connect to.

Verizon Terms of Service: [https://www.verizon.com/business/5g-edge-portal/legal.html](https://www.verizon.com/business/5g-edge-portal/legal.html)

## Install the Package

Install the SDK by adding the following dependency in your project's pom.xml file:

```xml
<dependency>
  <groupId>io.sdks</groupId>
  <artifactId>apimatic-verizon-sdk</artifactId>
  <version>1.0.0</version>
</dependency>
```

You can also view the package at:
https://central.sonatype.com/artifact/io.sdks/apimatic-verizon-sdk/1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| environment | [`Environment`](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/README.md#environments) | The API environment. <br> **Default: `Environment.PRODUCTION`** |
| httpClientConfig | [`Consumer<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Set up Http Client Configuration instance. |
| loggingConfig | [`Consumer<ApiLoggingConfiguration.Builder>`](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/api-logging-configuration-builder.md) | Set up Logging Configuration instance. |
| thingspaceOauthCredentials | [`ThingspaceOauthCredentials`](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/auth/oauth-2-client-credentials-grant.md) | The Credentials Setter for OAuth 2 Client Credentials Grant |
| vzM2MTokenCredentials | [`VzM2MTokenCredentials`](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| sessionTokenCredentials | [`SessionTokenCredentials`](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/auth/custom-header-signature-1.md) | The Credentials Setter for Custom Header Signature |
| thingspaceOauth1Credentials | [`ThingspaceOauth1Credentials`](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/auth/oauth-2-client-credentials-grant-1.md) | The Credentials Setter for OAuth 2 Client Credentials Grant |

The API client can be initialized as follows:

```java
import com.verizon.m5gedge.Environment;
import com.verizon.m5gedge.VerizonClient;
import com.verizon.m5gedge.authentication.SessionTokenModel;
import com.verizon.m5gedge.authentication.ThingspaceOauth1Model;
import com.verizon.m5gedge.authentication.ThingspaceOauthModel;
import com.verizon.m5gedge.authentication.VzM2MTokenModel;
import com.verizon.m5gedge.exceptions.ApiException;
import com.verizon.m5gedge.http.response.ApiResponse;
import com.verizon.m5gedge.models.OauthScopeThingspaceOauth;
import com.verizon.m5gedge.models.OauthToken;
import java.io.IOException;
import java.util.Arrays;
import org.slf4j.event.Level;

public class Program {
    public static void main(String[] args) {
        VerizonClient client = new VerizonClient.Builder()
            .loggingConfig(builder -> builder
                    .level(Level.DEBUG)
                    .requestConfig(logConfigBuilder -> logConfigBuilder.body(true))
                    .responseConfig(logConfigBuilder -> logConfigBuilder.headers(true)))
            .httpClientConfig(configBuilder -> configBuilder
                    .timeout(0))
            .thingspaceOauthCredentials(new ThingspaceOauthModel.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret"
                )
                .oauthScopes(Arrays.asList(
                        OauthScopeThingspaceOauth.DISCOVERYREAD,
                        OauthScopeThingspaceOauth.SERVICEPROFILEREAD
                    ))
                .build())
            .vzM2MTokenCredentials(new VzM2MTokenModel.Builder(
                    "VZ-M2M-Token"
                )
                .build())
            .sessionTokenCredentials(new SessionTokenModel.Builder(
                    "SessionToken"
                )
                .build())
            .thingspaceOauth1Credentials(new ThingspaceOauth1Model.Builder(
                    "OAuthClientId",
                    "OAuthClientSecret"
                )
                .build())
            .environment(Environment.PRODUCTION)
            .build();

    }
}
```

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| PRODUCTION | **Default** |
| STAGING | - |
| DEV | - |
| QA | - |
| MOCK_SERVER_FOR_LIMITED_AVAILABILITY_SEE_QUICK_START | - |

## Authorization

This API uses the following authentication schemes.

* [`thingspace_oauth (OAuth 2 Client Credentials Grant)`](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/auth/oauth-2-client-credentials-grant.md)
* [`VZ-M2M-Token (Custom Header Signature)`](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/auth/custom-header-signature.md)
* [`SessionToken (Custom Header Signature)`](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/auth/custom-header-signature-1.md)
* [`thingspace_oauth1 (OAuth 2 Client Credentials Grant)`](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/auth/oauth-2-client-credentials-grant-1.md)

## List of APIs

* [5G Edge Platforms](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/5g-edge-platforms.md)
* [Service Endpoints](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/service-endpoints.md)
* [Service Profiles](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/service-profiles.md)
* [Device Management](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/device-management.md)
* [Device Groups](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/device-groups.md)
* [Session Management](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/session-management.md)
* [Connectivity Callbacks](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/connectivity-callbacks.md)
* [Account Requests](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/account-requests.md)
* [Service Plans](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/service-plans.md)
* [Device Diagnostics](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/device-diagnostics.md)
* [Device Monitoring](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/device-monitoring.md)
* [Device Profile Management](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/device-profile-management.md)
* [E UICC Device Profile Management](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/e-uicc-device-profile-management.md)
* [Devices Locations](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/devices-locations.md)
* [Devices Location Subscriptions](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/devices-location-subscriptions.md)
* [Device Location Callbacks](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/device-location-callbacks.md)
* [Usage Trigger Management](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/usage-trigger-management.md)
* [Software Management Subscriptions V1](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-subscriptions-v1.md)
* [Software Management Licenses V1](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-licenses-v1.md)
* [Firmware V1](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/firmware-v1.md)
* [Software Management Callbacks V1](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-callbacks-v1.md)
* [Software Management Reports V1](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-reports-v1.md)
* [Software Management Subscriptions V2](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-subscriptions-v2.md)
* [Software Management Licenses V2](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-licenses-v2.md)
* [Campaigns V2](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/campaigns-v2.md)
* [Software Management Callbacks V2](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-callbacks-v2.md)
* [Software Management Reports V2](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-reports-v2.md)
* [Client Logging](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/client-logging.md)
* [Server Logging](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/server-logging.md)
* [Configuration Files](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/configuration-files.md)
* [Software Management Subscriptions V3](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-subscriptions-v3.md)
* [Software Management Licenses V3](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-licenses-v3.md)
* [Campaigns V3](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/campaigns-v3.md)
* [Software Management Reports V3](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-reports-v3.md)
* [Firmware V3](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/firmware-v3.md)
* [Account Devices](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/account-devices.md)
* [Software Management Callbacks V3](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/software-management-callbacks-v3.md)
* [SIM Securefor Io T Licenses](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sim-securefor-io-t-licenses.md)
* [Account Subscriptions](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/account-subscriptions.md)
* [Performance Metrics](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/performance-metrics.md)
* [Diagnostics Subscriptions](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/diagnostics-subscriptions.md)
* [Diagnostics Observations](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/diagnostics-observations.md)
* [Diagnostics History](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/diagnostics-history.md)
* [Diagnostics Settings](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/diagnostics-settings.md)
* [Diagnostics Callbacks](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/diagnostics-callbacks.md)
* [Diagnostics Factory Reset](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/diagnostics-factory-reset.md)
* [Cloud Connector Subscriptions](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/cloud-connector-subscriptions.md)
* [Cloud Connector Devices](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/cloud-connector-devices.md)
* [HPL Device Management](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/hpl-device-management.md)
* [Device Service Management](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/device-service-management.md)
* [Device Reports](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/device-reports.md)
* [Hyper Precise Location Callbacks](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/hyper-precise-location-callbacks.md)
* [Device Credential Management](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/device-credential-management.md)
* [Anomaly Settings](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/anomaly-settings.md)
* [Anomaly Triggers](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/anomaly-triggers.md)
* [Anomaly Triggers V2](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/anomaly-triggers-v2.md)
* [Wireless Network Performance](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/wireless-network-performance.md)
* [Managinge SIM Profiles](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/managinge-sim-profiles.md)
* [Device SMS Messaging](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/device-sms-messaging.md)
* [Device Actions](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/device-actions.md)
* [Thing Space Qualityof Service API Actions](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/thing-space-qualityof-service-api-actions.md)
* [Promotion Period Information](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/promotion-period-information.md)
* [Retrievethe Triggers](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/retrievethe-triggers.md)
* [Update Triggers](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/update-triggers.md)
* [SIM Actions](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sim-actions.md)
* [Global Reporting](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/global-reporting.md)
* [Devicerolecontroller](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/devicerolecontroller.md)
* [App Config Service](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/app-config-service.md)
* [Map Data Manager](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/map-data-manager.md)
* [Retrieve Rate Plan List](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/retrieve-rate-plan-list.md)
* [Create Price Plan Triggers](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/create-price-plan-triggers.md)
* [Update Price Plan Triggers](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/update-price-plan-triggers.md)
* [5G BI Device Actions](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/5g-bi-device-actions.md)
* [Sensor Insights Sensors](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sensor-insights-sensors.md)
* [Sensor Insights Devices](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sensor-insights-devices.md)
* [Sensor Insights Gateways](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sensor-insights-gateways.md)
* [Sensor Insights Smart Alerts](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sensor-insights-smart-alerts.md)
* [Sensor Insights Rules](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sensor-insights-rules.md)
* [Sensor Insights Health Score](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sensor-insights-health-score.md)
* [Sensor Insights Notification Groups](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sensor-insights-notification-groups.md)
* [Sensor Insights Users](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sensor-insights-users.md)
* [Sensor Insights Device Profile](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sensor-insights-device-profile.md)
* [Sensor Insights Smart Alert Metrics](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sensor-insights-smart-alert-metrics.md)
* [Accounts](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/accounts.md)
* [SMS](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/sms.md)
* [Exclusions](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/exclusions.md)
* [Billing](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/billing.md)
* [Targets](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/targets.md)
* [PWN](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/pwn.md)
* [Registration](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/controllers/registration.md)

## SDK Infrastructure

### Configuration

* [ApiLoggingConfiguration](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/api-logging-configuration.md)
* [ApiLoggingConfiguration.Builder](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/api-logging-configuration-builder.md)
* [ApiRequestLoggingConfiguration.Builder](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/api-request-logging-configuration-builder.md)
* [ApiResponseLoggingConfiguration.Builder](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/api-response-logging-configuration-builder.md)
* [Configuration Interface](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/configuration-interface.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfiguration.Builder](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [HttpProxyConfiguration](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/http-proxy-configuration.md)
* [HttpProxyConfiguration.Builder](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/http-proxy-configuration-builder.md)

### HTTP

* [Headers](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/headers.md)
* [HttpCallback Interface](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/http-callback-interface.md)
* [HttpContext](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/http-context.md)
* [HttpBodyRequest](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/http-body-request.md)
* [HttpRequest](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/api-helper.md)
* [FileWrapper](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/file-wrapper.md)
* [DateTimeHelper](https://www.github.com/sdks-io/java-verizon-sdk/tree/1.0.0/doc/date-time-helper.md)

