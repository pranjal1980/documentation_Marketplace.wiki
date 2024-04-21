Welcome to the documentation_Marketplace 

## change UI marketplace

###

Go to core>resources>views>ttemplates>basic>markets.blade.php

#Reaplace the div from line no 32 to 69 

##OLD CODE
```
<!-- </button>
                                    </h2>
                                    <div id="question-{{ $question->id }}" class="accordion-collapse collapse show">
                                        <div class="accordion-body">
                                            <ul class="list list--row odd-list__options">
                                                @forelse ($question->options as $option)
                                                    <li>
                                                        <button class="odd-list__option oddBtn @if (in_array($option->id, $optionsId)) active @endif @if ($option->locked) locked @endif" data-option_id="{{ $option->id }}">
                                                            <span class="odd-list__option-text">{{ __($option->name) }}</span>
                                                            <span class="odd-list__option-ratio">{{ rateData($option->odds) }} </span>
                                                        </button>
                                                    </li>
                                                @empty
                                                    <small class="text-muted"> @lang('No odds available for now')</small>
                                                @endforelse
                                            </ul>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        @empty -->
```

## NEW CODE
```
<div class="odd-list__body">
                    <div class="odd-list__body-content">
                        <div class="odd-list__title">@lang('Markets')</div>
                        @php $counter = 0; @endphp
                        <div class="row">
                            <div class="col-md-6">
                                @forelse ($game->questions as $question)
                                    @if ($counter % 2 == 0)
                                        <div id="question-{{ $question->id }}" class="@if ($question->locked) locked @endif" style="font-weigth:12px; border-radius:4px; display:inline-block;">
                                            <button type="button" style="padding: 2px 5px; border: none; font-size: 12px; width:14.35vw;background-color:#BD2525; color:white;" data-bs-toggle="collapse" data-bs-target="#question-{{ $question->id }}" aria-expanded="true">
                                                {{ __($question->title) }}
                                            </button>
                                            <div id="question-{{ $question->id }}" style="display: inline-block; padding: 0;">
                                                {{-- <ul class="list list--row odd-list__options" style="display: inline-block; padding: 0; width:15vw;"> --}}
                                                    @php $i = 0; @endphp
                                                    @forelse ($question->options as $option)
                                                        @php
                                                            $optionColor = ($i == 0) ? '#72BBEF' : '#FAA9BA';
                                                            $i++;
                                                        @endphp
                                                        <li style="display: inline-block; margin-right: 10px; margin-bottom: 5px;">
                                                            <button class="odd-list__option oddBtn" style="background-color: {{ $optionColor }};padding: 2px 5px; border: none; font-size: 12px;width:3.5vw;@if (in_array($option->id, $optionsId)) active @endif @if ($option->locked) locked @endif" data-option_id="{{ $option->id }}">
                                                                <span class= "odd-list__option-ratio" style="justify-content: center">{{ rateData($option->odds) }}</span>
                                                            </button>
                                                        </li>
                                                        @if ($i == 2) <!-- Break loop after two options -->
                                                            @break
                                                        @endif
                                                    @empty
                                                        <small class="text-muted"> @lang('No odds available for now')</small>
                                                    @endforelse
                                                {{-- </ul> --}}
                                            </div>
                                        </div>
                                    @endif
                                    @php $counter++; @endphp
                                @empty
                                    <div class="empty-message mt-3">
                                        <img class="img-fluid" src="{{ asset($activeTemplateTrue . '/images/empty_message.png') }}" alt="@lang('image')">
                                        <p>@lang('No markets available for now')</p>
                                    </div>
                                @endforelse
                            </div>
                            <div class="col-md-6">
                                @forelse ($game->questions as $question)
                                    @if ($counter % 2 != 0)
                                        <div id="question-{{ $question->id }}" class="@if ($question->locked) locked @endif" style="font-weigth:12px; border-radius:4px; display:inline-block;">
                                            <button type="button" style="padding: 2px 5px; border: none; font-size: 12px; width:14.35vw ;background-color:#BD2525;color:white;
                                            " data-bs-toggle="collapse" data-bs-target="#question-{{ $question->id }}" aria-expanded="true">
                                                {{ __($question->title) }}
                                            </button>
                                            <div id="question-{{ $question->id }}" style="display: inline-block; padding: 0;">
                                                {{-- <ul class="list list--row odd-list__options" style="display: inline-block; padding: 0; width:15vw;"> --}}
                                                    @php $i = 0; @endphp
                                                    @forelse ($question->options as $option)
                                                        @php
                                                            $optionColor = ($i == 0) ? '#72BBEF' : '#FAA9BA';
                                                            $i++;
                                                        @endphp
                                                        <li style="display: inline-block; margin-right: 10px; margin-bottom: 5px;">
                                                            <button class="odd-list__option oddBtn" style="background-color: {{ $optionColor }};padding: 2px 5px; border: none; font-size: 12px; width:3.5vw;@if (in_array($option->id, $optionsId)) active @endif @if ($option->locked) locked @endif" data-option_id="{{ $option->id }}">
                                                                <span class= "odd-list__option-ratio" style="justify-content: center">{{ rateData($option->odds) }}</span>
                                                            </button>
                                                        </li>
                                                        @if ($i == 2) <!-- Break loop after two options -->
                                                            @break
                                                        @endif
                                                    @empty
                                                        <small class="text-muted"> @lang('No odds available for now')</small>
                                                    @endforelse
                                                {{-- </ul> --}}
                                            </div>
                                        </div>
                                    @endif
                                    @php $counter++; @endphp
                                @empty
                                    <div class="empty-message mt-3">
                                        <img class="img-fluid" src="{{ asset($activeTemplateTrue . '/images/empty_message.png') }}" alt="@lang('image')">
                                        <p>@lang('No markets available for now')</p>
                                    </div>
                                @endforelse
                            </div>
                        </div>
                    </div>
                </div>
```



![markettt](https://github.com/pranjal1980/documentation_Marketplace/assets/153619542/0800aa25-209f-4bd4-932d-a702e275e018)



