# FittingRoom.ai

### A personalized virtual fitting room powered by a user-trained image model

FittingRoom.ai is an iOS product prototype that turns a small set of selfies into a reusable personalization layer for AI-generated fashion experiences. Instead of pasting a face onto a stock model, the system trains a dedicated LoRA for each user, stores the resulting model reference, and prepares it for realistic outfit visualization.

The project demonstrates the end-to-end work behind an AI product: native onboarding, authenticated uploads, asynchronous model training, webhook-driven state updates, storage security, and a path from prototype to a consumer wardrobe product.

## The problem

Online fashion discovery is still built around generic product photography. Customers cannot easily answer the question that matters most: **what would this look like on me?**

FittingRoom.ai is designed around a durable user model that can be reused across clothing items and prompts. That creates a faster experience after onboarding and a foundation for saved wardrobes, outfit exploration, and personalized recommendations.

## Core workflow

```mermaid
flowchart LR
    A[Create account] --> B[Select 8+ selfies]
    B --> C[Upload to Supabase Storage]
    C --> D[Invoke train-lora Edge Function]
    D --> E[Package images and start fal.ai training]
    E --> F[Receive completion webhook]
    F --> G[Persist user model ID]
    G --> H[Generate personalized outfit imagery]
```

## Product capabilities

- Email/password authentication with Supabase Auth
- Native multi-image selection using PhotosUI
- User-scoped image uploads to Supabase Storage
- Server-side orchestration through Supabase Edge Functions
- Asynchronous LoRA training with fal.ai
- Webhook-based model completion flow
- Profile state that links each user to a trained model
- Architecture ready for wardrobe storage and personalized generation

## Architecture

The iOS client owns interaction and upload UX. Sensitive AI operations remain behind Edge Functions, which validate the user, prepare training assets, call fal.ai, and update Postgres after the provider webhook completes.

| Layer | Technology | Responsibility |
|---|---|---|
| Client | Swift, SwiftUI, PhotosUI | Authentication, image selection, progress, and app state |
| Platform | Supabase Auth + Postgres | Identity and user-model metadata |
| Storage | Supabase Storage | User-scoped training assets |
| Orchestration | Supabase Edge Functions, TypeScript/Deno | Training requests, provider integration, and webhooks |
| AI | fal.ai Flux LoRA | Per-user model training and personalized inference |

## Engineering highlights

- **Long-running AI jobs:** the app treats submission and completion as separate events instead of holding a mobile request open until training finishes.
- **Webhook state reconciliation:** provider callbacks update the canonical profile record, allowing any client session to recover the latest training state.
- **Security boundary:** service credentials and provider calls live server-side; users operate through scoped Supabase sessions and storage policies.
- **Reusable personalization:** a trained model ID becomes a durable primitive for multiple future experiences rather than a one-off generated image.

## Implementation status

| Capability | Status |
|---|---|
| Supabase authentication | Implemented |
| Training-image selection and upload | Implemented |
| Edge Function training submission | Implemented |
| fal.ai LoRA training | Validated |
| Completion webhook | Implemented; end-to-end verification remains |
| Outfit generation experience | Planned next phase |
| Wardrobe management | Product roadmap |

This repository is an active prototype. The completed foundation proves the highest-risk integration path; the consumer wardrobe and generation surfaces are the next product layer.

## Repository guide

```text
FittingRoom/                 Native iOS application
  FittingRoomApp.swift      App entry point and auth routing
  TrainingScreen.swift      Selfie selection, upload, and training UX
  SupabaseClient.swift      Backend client configuration
supabase/
  functions/train-lora/     AI training orchestration
  functions/training-webhook-handler/
                             Provider completion callback
  migrations/               Database and policy changes
Blueprint.md                Product, architecture, and delivery notes
```

## Local development

Requirements: Xcode, an iOS simulator or device, a Supabase project, the Supabase CLI for Edge Functions, and fal.ai credentials.

1. Open `FittingRoom.xcodeproj` in Xcode.
2. Configure the Supabase URL and anonymous key through the app's expected `Info.plist` entries.
3. Apply the database/storage configuration and deploy the training functions under `supabase/functions/`.
4. Add provider credentials to Supabase Edge Function secrets.
5. Run the app and complete the authentication and training-image flow.

## Why this project matters

FittingRoom.ai is a compact example of forward-deployed engineering: start with a valuable user outcome, identify the riskiest external dependency, build the integration across client and backend boundaries, and leave a clear path from working prototype to scalable product.
