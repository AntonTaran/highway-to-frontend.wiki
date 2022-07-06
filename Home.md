<!-- Name your ADR with same syntax as others (running number + name), e.g.: 004-my-adr-of-something.md. Then Github Actions can autopublish it to devportal wiki -->
# Snackbar handling

## Status
In Development

<!-- In Development, Proposed, Accepted, Rejected, Superseded, Deprecated -->

## Import
```ts
import { showSuccessSnackbar, showErrorSnackbar } from "@devportal/client-core/snackbar";
```
This is an extension of [react-toastify](https://fkhadra.github.io/react-toastify/introduction/) and [Alert](https://mui.com/material-ui/api/alert/) from @mui/material;

## Props

#### showSuccessSnackbar
| **Name**      |  **Type**                      | **Default**        | **Description**               |
| ------------- | -------------------------- | -------------- | -----------               |
| message       | string                     | -              | The message to display.   |
| position      | ToastPosition I undefined  | BOTTOM_LEFT    | The position of snackbar. |

#### showErrorSnackbar
| **Name**      |  **Type**                          | **Default**        | **Description**           |
| ------------- | ---------------------------------- | ------------------ | -----------               |
| defaultMessage         | string I undefined        | -                  | The message to display.   |
| instruction            | string I undefined I null | -                  | The instruction to display. | 
| requestError           | AxiosError I undefined    | -                  | The Axios error. |
| isCopyControlAvailable | boolean I undefined       | -                  | If true, the snackbar will show copy button. | 
| onRetry                | func I undefined          | -                  | Callback fired on click button "Retry". |
| position               | To   astPosition I undefined | BOTTOM_LEFT        | The position of snackbar. |


## Error message display conditions
![instruction conditions](./assets/message_conditions.png)
## Examples

#### Ex.1

```ts
enum NumericErrorCode {
  PROMOTION_IN_PROGRESS = 1,
}

const mapNumericErrorCodeToMessage = {
[NumericErrorCode.PROMOTION_IN_PROGRESS]: "Promotion is in progress. Please try again later."
}

Usage

showErrorSnackbar({
    defaultMessage: "An error occurred loading the page.",
    requestError: "AxiosError (with numericErrorCode NumericErrorCode.PROMOTION_IN_PROGRESS)"
})
```
**Result**  
```
Message: "Promotion is in progress. Please try again later."
Instruction: -
```

#### Ex.2

```ts
enum NumericErrorCode {
  PROMOTION_IN_PROGRESS = 1,
}

const mapNumericErrorCodeToMessage = {
[NumericErrorCode.PROMOTION_IN_PROGRESS]: "Promotion is in progress. Please try again later."
}

Usage

showErrorSnackbar({
    defaultMessage: "An error occurred loading the page.",
    requestError: "AxiosError (with numericErrorCode NumericErrorCode.PROMOTION_IN_PROGRESS)"
})
```
**Result**  
```
Message: "Promotion is in progress. Please try again later."
Instruction: -

## Error instruction display conditions
![instruction conditions](./assets/instruction_conditions.png)


