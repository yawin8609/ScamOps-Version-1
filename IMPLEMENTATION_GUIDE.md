# Complete Implementation Guide

## Components to Create

Copy these EXACT implementations into the respective files:

### `/cyber training/js/components/EmailSimulation.js`

```javascript
const EmailSimulation = {
    currentIndex: 0,
    showFeedback: false,
    userChoice: null,
    
    init() {
        this.currentIndex = 0;
        this.showFeedback = false;
        this.userChoice = null;
        this.render();
    },
    
    handleChoice(isPhishing) {
        this.userChoice = isPhishing;
        this.showFeedback = true;
        const correct = isPhishing === EMAILS_DATA[this.currentIndex].isPhishing;
        App.updateStats(correct);
        this.render();
    },
    
    nextEmail() {
        this.currentIndex = (this.currentIndex + 1) % EMAILS_DATA.length;
        this.showFeedback = false;
        this.userChoice = null;
        this.render();
    },
    
    render() {
        const email = EMAILS_DATA[this.currentIndex];
        const isCorrect = this.userChoice === email.isPhishing;
        
        const container = document.getElementById('simulation-container');
        container.innerHTML = `
            <div class="max-w-4xl mx-auto space-y-6 animate-slide-up">
                <div class="flex items-center justify-between">
                    <div class="flex items-center gap-3">
                        <div class="p-2 rounded-lg" style="background: rgba(3,2,19,0.1);">
                            ${App.getIcon('mail', 'icon-lg')}
                        </div>
                        <div>
                            <h2>Email Phishing Simulation</h2>
                            <p class="text-muted-foreground">
                                Email ${this.currentIndex + 1} of ${EMAILS_DATA.length}
                            </p>
                        </div>
                    </div>
                    <span class="badge ${email.difficulty === 'easy' ? 'badge-secondary' : email.difficulty === 'medium' ? 'badge-default' : 'badge-destructive'}">${email.difficulty}</span>
                </div>
                
                <div class="card p-6">
                    <div class="space-y-4">
                        <div class="pb-4 border-b">
                            <div class="grid gap-2">
                                <div class="flex gap-4">
                                    <span class="text-muted-foreground" style="min-width: 100px;">From:</span>
                                    <span class="font-medium">${email.from}</span>
                                </div>
                                <div class="flex gap-4">
                                    <span class="text-muted-foreground" style="min-width: 100px;">Subject:</span>
                                    <span class="font-medium">${email.subject}</span>
                                </div>
                            </div>
                        </div>
                        
                        <div class="p-4 rounded-lg" style="background: var(--muted); min-height: 200px; white-space: pre-wrap; font-family: monospace;">${email.body}</div>
                    </div>
                </div>
                
                ${!this.showFeedback ? `
                    <div class="flex gap-4 justify-center">
                        <button class="btn btn-outline btn-lg" onclick="EmailSimulation.handleChoice(false)" style="min-width: 200px;">
                            ✓ Safe Email
                        </button>
                        <button class="btn btn-destructive btn-lg" onclick="EmailSimulation.handleChoice(true)" style="min-width: 200px;">
                            ⚠ Phishing Attempt
                        </button>
                    </div>
                ` : `
                    <div class="card p-6" style="border: 2px solid ${isCorrect ? '#16a34a' : '#dc2626'}; background: ${isCorrect ? 'rgba(34,197,94,0.1)' : 'rgba(239,68,68,0.1)'};">
                        <div class="space-y-4">
                            <div class="flex items-center gap-3">
                                ${isCorrect ? 
                                    App.getIcon('check-circle', 'icon-xl', 'stroke: #16a34a;') : 
                                    App.getIcon('x-circle', 'icon-xl', 'stroke: #dc2626;')
                                }
                                <div>
                                    <h3 style="color: ${isCorrect ? '#16a34a' : '#dc2626'};">${isCorrect ? 'Correct!' : 'Incorrect'}</h3>
                                    <p style="color: ${isCorrect ? '#16a34a' : '#dc2626'}; opacity: 0.9;">
                                        This email ${email.isPhishing ? 'is a phishing attempt' : 'is legitimate'}
                                    </p>
                                </div>
                            </div>
                            
                            ${email.isPhishing && email.redFlags.length > 0 ? `
                                <div>
                                    <h4 class="mb-2">🚩 Red Flags to Watch For:</h4>
                                    <ul class="space-y-1 ml-4">
                                        ${email.redFlags.map(flag => `<li style="opacity: 0.8;">• ${flag}</li>`).join('')}
                                    </ul>
                                </div>
                            ` : !email.isPhishing ? `
                                <div>
                                    <h4 class="mb-2">✅ Why This is Safe:</h4>
                                    <ul class="space-y-1 ml-4">
                                        <li style="opacity: 0.8;">• Legitimate domain from known sender</li>
                                        <li style="opacity: 0.8;">• No requests for sensitive information</li>
                                        <li style="opacity: 0.8;">• No urgency or threats</li>
                                        <li style="opacity: 0.8;">• Professional and expected communication</li>
                                    </ul>
                                </div>
                            ` : ''}
                            
                            <button class="btn btn-primary btn-full" onclick="EmailSimulation.nextEmail()">Next Email</button>
                        </div>
                    </div>
                `}
            </div>
        `;
    }
};
```

### `/cyber training/js/components/ProgressTracker.js`

```javascript
const ProgressTracker = {
    render(stats) {
        const total = stats.correct + stats.incorrect;
        const accuracy = total > 0 ? Math.round((stats.correct / total) * 100) : 0;
        
        return `
            <div class="card p-6">
                <div class="space-y-6">
                    <div class="flex items-center gap-3">
                        ${App.getIcon('award', 'icon', 'stroke: #eab308;')}
                        <h3>Your Progress</h3>
                    </div>
                    
                    <div class="grid grid-cols-3 gap-4">
                        <div class="text-center p-4 rounded-lg" style="background: var(--green-50); border: 1px solid var(--green-200);">
                            <div class="text-2xl" style="color: var(--green-600);">${stats.correct}</div>
                            <div class="text-sm text-muted-foreground mt-1">Correct</div>
                        </div>
                        <div class="text-center p-4 rounded-lg" style="background: var(--red-50); border: 1px solid var(--red-200);">
                            <div class="text-2xl" style="color: var(--red-600);">${stats.incorrect}</div>
                            <div class="text-sm text-muted-foreground mt-1">Incorrect</div>
                        </div>
                        <div class="text-center p-4 rounded-lg" style="background: var(--blue-50); border: 1px solid var(--blue-200);">
                            <div class="text-2xl" style="color: var(--blue-600);">${accuracy}%</div>
                            <div class="text-sm text-muted-foreground mt-1">Accuracy</div>
                        </div>
                    </div>
                    
                    <div class="space-y-2">
                        <div class="flex items-center justify-between text-sm">
                            <span class="text-muted-foreground">Overall Performance</span>
                            <span>${accuracy}%</span>
                        </div>
                        <div class="progress" style="height: 0.75rem;">
                            <div class="progress-bar" style="width: ${accuracy}%;"></div>
                        </div>
                    </div>
                    
                    <div class="space-y-3 pt-4 border-t">
                        <div class="flex items-start gap-3">
                            ${App.getIcon('target', 'icon', 'stroke: var(--primary);')}
                            <div>
                                <h4 class="text-sm">Keep Practicing!</h4>
                                <p class="text-sm text-muted-foreground">
                                    ${accuracy >= 80 ? 
                                        "Excellent work! You're getting really good at spotting threats." : 
                                        accuracy >= 60 ? 
                                        "Good progress! Keep practicing to improve your accuracy." : 
                                        total === 0 ? 
                                        "Start practicing to improve your cybersecurity awareness!" : 
                                        "Keep learning! Review the red flags to improve your skills."}
                                </p>
                            </div>
                        </div>
                        
                        ${total >= 10 && accuracy >= 90 ? `
                            <div class="flex items-start gap-3 p-3 rounded-lg" style="background: var(--yellow-50); border: 1px solid var(--yellow-200);">
                                ${App.getIcon('trending-up', 'icon', 'stroke: var(--yellow-600);')}
                                <div>
                                    <h4 class="text-sm" style="color: var(--yellow-700);">Security Expert! 🎉</h4>
                                    <p class="text-sm" style="color: var(--yellow-600);">
                                        You're doing an amazing job identifying threats!
                                    </p>
                                </div>
                            </div>
                        ` : ''}
                    </div>
                </div>
            </div>
        `;
    }
};
```

### `/cyber training/js/components/AchievementBadges.js`

```javascript
const AchievementBadges = {
    render(stats) {
        const total = stats.correct + stats.incorrect;
        const accuracy = total > 0 ? Math.round((stats.correct / total) * 100) : 0;
        
        // Determine current level
        let level = { level: "Beginner", icon: "🔰", color: "from-gray-400 to-gray-500", rank: 1 };
        if (stats.correct >= 100) level = { level: "Cyber Guardian", icon: "👑", color: "from-purple-500 to-pink-500", rank: 6 };
        else if (stats.correct >= 50) level = { level: "Security Pro", icon: "🛡️", color: "from-blue-500 to-cyan-500", rank: 5 };
        else if (stats.correct >= 25) level = { level: "Threat Hunter", icon: "🔍", color: "from-green-500 to-emerald-500", rank: 4 };
        else if (stats.correct >= 10) level = { level: "Rising Star", icon: "⭐", color: "from-yellow-500 to-orange-500", rank: 3 };
        else if (stats.correct >= 1) level = { level: "First Victory", icon: "🎯", color: "from-gray-500 to-gray-600", rank: 2 };
        
        const achievements = [
            { id: "first", title: "First Victory", desc: "Get your first answer correct", icon: "🎯", unlocked: stats.correct >= 1 },
            { id: "10", title: "Rising Star", desc: "Answer 10 questions correctly", icon: "⭐", unlocked: stats.correct >= 10 },
            { id: "25", title: "Threat Hunter", desc: "Answer 25 questions correctly", icon: "🔍", unlocked: stats.correct >= 25 },
            { id: "50", title: "Security Pro", desc: "Answer 50 questions correctly", icon: "🛡️", unlocked: stats.correct >= 50 },
            { id: "100", title: "Cyber Guardian", desc: "Answer 100 questions correctly", icon: "👑", unlocked: stats.correct >= 100 },
            { id: "acc70", title: "Sharp Eye", desc: "Achieve 70% accuracy (min. 10 answers)", icon: "👁️", unlocked: total >= 10 && accuracy >= 70 },
            { id: "acc80", title: "Expert Detector", desc: "Achieve 80% accuracy (min. 20 answers)", icon: "🎓", unlocked: total >= 20 && accuracy >= 80 },
            { id: "acc90", title: "Master Defender", desc: "Achieve 90% accuracy (min. 30 answers)", icon: "🏆", unlocked: total >= 30 && accuracy >= 90 },
            { id: "quiz", title: "Quiz Master", desc: "Complete the timed quiz", icon: "⚡", unlocked: stats.quizCompleted > 0 },
            { id: "quiz3", title: "Persistent Learner", desc: "Complete quiz 3 times", icon: "🔥", unlocked: stats.quizCompleted >= 3 }
        ];
        
        const unlockedCount = achievements.filter(a => a.unlocked).length;
        const progress = Math.round((unlockedCount / achievements.length) * 100);
        
        return `
            <div class="card p-5">
                <div class="space-y-4">
                    <div class="flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            ${App.getIcon('award', 'icon', 'stroke: #eab308;')}
                            <h3 class="text-base">Achievements</h3>
                        </div>
                        <span class="badge badge-secondary text-xs">${unlockedCount}/${achievements.length}</span>
                    </div>
                    
                    <div class="rounded-xl p-5 text-white relative overflow-hidden" style="background: linear-gradient(to right, ${level.color}); box-shadow: 0 8px 24px rgba(0,0,0,0.15);">
                        <div style="position: absolute; top: 0; right: 0; width: 8rem; height: 8rem; background: rgba(255,255,255,0.2); border-radius: 9999px; filter: blur(48px);"></div>
                        <div class="relative flex items-center justify-between">
                            <div class="flex items-center gap-4">
                                <div class="text-5xl animate-wiggle">${level.icon}</div>
                                <div>
                                    <div class="text-xs opacity-80">Current Level</div>
                                    <div class="text-xl">${level.level}</div>
                                    <div class="text-sm opacity-90 mt-0.5">${stats.correct} correct answers</div>
                                </div>
                            </div>
                            <div class="text-right">
                                <div class="text-xs opacity-80">Rank</div>
                                <div class="text-3xl">${level.rank}</div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="space-y-1.5">
                        <div class="flex justify-between text-xs text-muted-foreground">
                            <span>Overall Progress</span>
                            <span>${progress}%</span>
                        </div>
                        <div class="progress" style="height: 0.5rem;">
                            <div class="progress-bar" style="width: ${progress}%;"></div>
                        </div>
                    </div>
                    
                    <div class="space-y-3" style="max-height: 300px; overflow-y: auto;">
                        ${achievements.map(a => `
                            <div class="p-4 rounded-lg border-2 transition" style="
                                border-color: ${a.unlocked ? 'rgba(3,2,19,0.2)' : 'var(--border)'};
                                background: ${a.unlocked ? 'rgba(3,2,19,0.05)' : 'var(--muted)'};
                                opacity: ${a.unlocked ? '1' : '0.6'};
                            ">
                                <div class="flex items-start gap-3">
                                    <div class="text-3xl flex-shrink-0 ${!a.unlocked ? 'grayscale' : ''}">${a.unlocked ? a.icon : '🔒'}</div>
                                    <div class="flex-1 min-w-0">
                                        <div class="flex items-center gap-2 mb-1">
                                            <h4 class="text-sm">${a.title}</h4>
                                            ${a.unlocked ? '<span class="badge badge-secondary text-xs" style="background: rgba(34,197,94,0.1); color: #16a34a;">✓</span>' : ''}
                                        </div>
                                        <p class="text-xs text-muted-foreground">${a.desc}</p>
                                    </div>
                                </div>
                            </div>
                        `).join('')}
                    </div>
                </div>
            </div>
        `;
    }
};
```

## Pattern for Other Components

All other components (PopupSimulation, MessageSimulation, SocialSimulation, QuizMode) follow the same pattern:

1. Object with `init()` method
2. State variables (currentIndex, showFeedback, etc.)
3. `render()` method that updates `innerHTML`
4. Event handlers as methods
5. Call `App.updateStats(correct)` when answer is checked

## Quick Setup Steps

1. Copy all data files from React components to `/js/data/` folder
2. Use EmailSimulation.js as template for other simulations
3. Copy ProgressTracker and AchievementBadges exactly as shown
4. Create ReportFraud and GetHelp components (see next section)
5. Test in browser!

## Testing Checklist

- [ ] Dashboard loads with stats
- [ ] All 4 training modules work
- [ ] Quiz mode functions with timer
- [ ] Stats persist on refresh
- [ ] Achievements unlock correctly
- [ ] Report Fraud modal opens
- [ ] Get Help sidebar opens
- [ ] Responsive on mobile
- [ ] All animations work
- [ ] No console errors
