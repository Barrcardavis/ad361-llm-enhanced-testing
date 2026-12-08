# ad361-llm-enhanced-testing

## Step 1: Create Your Own Test Ideas
<img width="703" height="240" alt="image" src="https://github.com/user-attachments/assets/e402e850-8166-408e-8d86-2c0f841f73a8" />

## Step 2: General Prompt
Create tests for a vacation booking application.

### Complete Response
1. Test creating a reservation.
2. Test cancelling a reservation.
3. Test modifying a reservation.
4. Test pricing calculations.
5. Test user login.
6. Test availability.
7. Test invalid dates.
8. Test maximum occupancy.

### Evaluation Table
### Step 2: General Prompt Evaluation
<img width="693" height="349" alt="image" src="https://github.com/user-attachments/assets/7c207338-11a4-458f-8238-e82f150994e3" />

## Step 3: Contextual Prompt
You are assisting a software tester. Generate 10 test ideas for the North Vacation Booking application.

Requirements:
- Reservation length: 1–31 nights
- 1–12 guests
- $200 per night
- One-time $50 cleaning fee
- Each guest over five costs $25 per night
- Check-in must occur before checkout
- Checkout day is not charged
- All nights must be available
- Invalid data must produce an error
- Unavailable dates must produce an unavailable error

Use:
- Boundary value analysis
- Equivalence partitioning
- Error handling

For each test idea provide:
- Requirement tested
- Inputs
- Expected result

Do not invent requirements that are not listed.
I am responsible for the final testing decisions and will review all suggestions.

## Step 3: AI Response
1. 1-night reservation
2. 31-night reservation
3. 32-night reservation
4. 12 guests
5. 13 guests
6. Check-in after checkout
7. Unavailable dates
8. Pricing for 5 guests
9. Pricing for 6 guests
10. Cleaning fee verification

## Step 4: Evaluate Contextual Response
<img width="695" height="361" alt="image" src="https://github.com/user-attachments/assets/10cf6915-9e45-4368-ba6a-86e164e84d43" />

## Step 5: Compare the Prompts
### Which prompt produced more useful test ideas?
The contextual prompt produced more useful test ideas because it included the application requirements and testing objectives.

### How did adding requirements change the response?

The LLM generated requirement-based tests with specific boundaries and pricing scenarios instead of generic test suggestions.

### One weakness in the general response

The response introduced unsupported assumptions such as login, reservation cancellation, and reservation modification.

### One weakness in the contextual response

Some test ideas lacked exact values and calculations and required human refinement.

### One new AI-generated idea I had not considered

Verify pricing for a reservation with six guests to ensure the additional guest fee is applied correctly.

### One test idea I created that the LLM missed

Verify that the checkout day is not counted as a reserved night.

## Step 6: Final Test Cases
<img width="695" height="260" alt="image" src="https://github.com/user-attachments/assets/a8ea562d-6491-4372-b04c-a0c0083336c0" />

## Step 7: Reflection
### 1. What did the LLM help you complete more quickly?

The LLM helped generate test ideas and identify boundary-value scenarios quickly.

### 2. What information did the LLM misunderstand, overlook, or invent?

The general prompt produced unsupported assumptions such as login, cancellation, and reservation modification functionality.

### 3. What knowledge did you need to evaluate its response?

I needed knowledge of the application's requirements, boundary-value analysis, and pricing calculations.

### 4. What could happen if a tester used the response without reviewing it?

The tester could create tests for requirements that do not exist and miss important business rules.

### 5. Which testing decisions should remain the responsibility of the tester?

Requirement interpretation, risk assessment, defect evaluation, expected results, and final approval of test cases should remain the responsibility of the tester.

